---
layout: post
title: "Fixing Multi-GPU performance, part 2"
date: 2026-12-18 18:00 +0200
categories: Wayland
---

Last time, [in part 1](/wayland/2026/07/31/fixing-multi-gpu.html), I described how we moved multi-gpu copies from apps to the compositor, to allow skipping those copies whenever possible... with the very big caveat that skipping the copies wasn't possible all that often.

Many things, like HDR or even just playing games in windowed mode would thus cause a big performance downgrade. I also mentioned that I'm working on fixing that, and that work is merged now!

# How compositing worked so far
KWin had support for multiple graphics cards for a long time, but it was very limited in some ways. On startup, it chose one "primary" GPU to use for rendering, and had to stick to it.

When you connected a display to a different GPU than the primary one, KWin rendered the image for it on the the primary one, and then copied the result over to the correct GPU.

This, as you can imagine, isn't ideal for performance, especially when the app is rendering on the correct GPU already. Instead of
- app renders on GPU 2
- compositor composites on GPU 2
- GPU 2 displays the result

you get
- app renders on GPU 2
- app or compositor copies the result to GPU 1
- compositor composites on GPU 1
- compositor copies the result to GPU 2
- GPU 2 displays the result

Each unnecessary copy can, depending on the setup, cause a performance drop of a few percent (most games on most laptops) to making games completely unplayable (external GPUs).

# The solution
How to fix this is pretty obvious: Instead of compositing on one GPU, and copying the result around, "just" composite on the GPU the display is connected to. In combination with the linux-dmabuf protocol version 6, apps give KWin buffers on GPU 2, KWin composites on GPU 2, and everything is *perfect*. The actual implementation of that was much less simple, to say the least.

To start, I added support for switching the primary GPU without having to restart KWin.

One advantage KWin already had for achieving this intermediary goal was support for recovering from GPU resets. A GPU reset is pretty much what it sounds like: If the GPU hangs or misbehaves in some way, the driver "resets" it. It can be more or less invasive with resets; in an ideal world, no app except for the one that caused the problem would be affected, but in practice, the driver may need to go as far as to delete the entire contents of the video memory.

To handle GPU resets, KWin had support for "restarting" compositing. That terminology is kind of misleading nowadays; it comes from X11 times where it would actually stop acting as an X11 compositor, and then start doing so again. What it does in a Wayland world is to tear down all the rendering parts of KWin - OpenGL resources, graphical effects and the buffers used for compositing - and then create it all again from scratch.

One big thing blocking GPU switching with compositing restarts was that KWin uses Qt internally for some rendering, for internal windows (task switcher, window decoration context menus) and various effects like the Overview.

# Fixing the QPA
The **Q**t **P**latform **A**bstraction does exactly what the name says, it abstracts away the platform, so Qt can work on many platforms with only minor differences in toolkit and application code. KWin is its own "platform" in this regard, since it's very different from how Qt apps normally operate on the Linux desktop.

In the past, KWin's QPA plugin used a shared OpenGL context for graphics resources - KWin shared textures with Qt for window thumbnails, and Qt shared textures with KWin for presenting effects. That shared OpenGL context was additionally global, and persisted across compositing restarts, so it completely blocked changing the primary GPU.

At first, I only made it possible to replace that shared context. Whenever compositing is stopped, we also close all Qt windows, which makes Qt destroy its OpenGL context. Then we can change the shared context, and when Qt next needs OpenGL after starting compositing again, it just creates a new context with the new shared context.

Later I went a step further though, and got rid of the shared OpenGL context alltogether:

QtQuick effects rendered on the screen by first rendering to an offscreen texture, and then during compositing, copying that offscreen texture to the screen in effect code. This part I replaced by making QtQuick effects use KWin `Item`s for presentation, which means they share a lot of code with how Wayland surfaces are rendered.[^8] Instead of OpenGL textures, the effects now use dma buffers, and any multi-gpu copy handling for Wayland surfaces automatically works for QtQuick effects as well.

For window thumbnails, KWin renders them into a `Swapchain` of dma buffers, and then imports those into Qt's OpenGL context.

With those changes in, not only do we not need to care about any shared contexts or which GPU Qt uses anymore, we don't actually need to care (in most of KWin) that Qt uses OpenGL! Put differently, if you change KWin to use a Vulkan renderer, Qt's KWin plugins don't need porting to Vulkan anymore, they can just continue using OpenGL.[^1]

With the QPA ported away from the shared context, it was possible to switch the GPU when restarting compositing, but actually using multiple GPUs at the same time required a fair bit more to be done.

# Porting effects
All the KWin effects, like blur, zoom, wobbly windows and so on, assumed KWin rendered on one GPU, with one OpenGL context.

Luckily, we've already spent some time porting as many effects as possible either to Qt, or to KWin `Item`s, which means they were automatically taken care of, and the number of effects that needed changes to be multi-GPU aware wasn't so daunting anymore.

There were still a whole bunch of effects to port, but the most annoying ones were `OffscreenEffect` and Zoom.

# OffscreenEffect
Offscreen effects are how wobbly windows, invert, burn-my-windows and a lot of other effects operate: The window gets rendered into an offscreen texture, and then that texture is rendered to the screen, optionally with transformations or a shader provided by the effect.

Previously, effects loaded that shader directly, and set it on each window they wanted to modify. That of course can't work if the window might be rendered by any GPU. Instead, we now store the shader path, and all the uniforms[^4], and the shader is loaded on demand by the relevant GPU.

Another problem with `OffscreenEffect` was the cross fade effect, which takes a single snapshot of the window, and then animates that snapshot with a shader for many frames. That snapshot is not associated with any specific GPU, so I made it render the snapshot on the "primary" GPU, and copy the result to wherever it's needed.

# Zoom
Previously, the zoom effect copied the contents of each screen after rendering, and when rendering itself, it stitched those snapshots together into a zoomed-in image. Besides being inefficient, everything about that breaks once the screens are rendered by different GPUs.

Instead, the effect now renders the part of the scene it actually wants to present into an offscreen texture for the screen that's about to be rendered, and then simply presents that offscreen texture. Any needed multi-GPU copies are handled just like when rendering the screen normally.

Implementing this in a sane way required more iterations than it may sound like, but either way the effect is now multi-GPU compatible and also renders way fewer pixels, so it's a bit better performance-wise as well. As another good side-effect, it made it easier to optionally make zoom per-screen.

# Explicit sync
Explicit sync in Wayland uses drm syncobj timelines[^5], which need to be imported into a drm node to be useful.

Luckily KWin (like all Wayland compositors I know of) asynchronously waits on the relevant timeline point to be signaled on the CPU, rather than doing anything with it on the GPU, so which GPU the timeline is imported to doesn't matter at all.

Well, it *almost* doesn't matter, there are some problems:
- on some drivers, importing a timeline into a drm node wakes up the GPU. This was fixed at least for amdgpu in recent kernels, but for the time being, we need to prefer the "primary" GPU for explicit sync to avoid problems with power management on laptops.
- hotunplugging the GPU the timeline is imported to can result in timeline points that never get signaled. I haven't hit this myself (yet?) but it could result in windows stopping to render on GPU hotunplug, even if the app switches to another GPU
- hotunplugging the only GPU in a system that supports explicit sync requires removing explicit sync support from the compositor at runtime, which I'm not confident all applications handle correctly.

Proposals to allow this CPU-side waiting to be done without any GPU (since the hardware isn't actually accessed for any part of this!) have not been successful so far, but I still hope it will be fixed eventually.

# Video playback
One of the last blockers for compositing on multiple GPUs was that KWin's infrastructure for multi-GPU copies didn't support YUV[^2] buffers. YUV is a pixel encoding very widely used for video, and supporting it is required for efficient video playback.

KWin has supported YUV formats in general for quite a while, including for multi-GPU copies with EGL, but for some hardware setups you need to use Vulkan to do multi-GPU copies[^3]. That wasn't a big deal while we had one primary GPU, since we could just limit YUV support to that one, but if we need to render on multiple GPUs, it's all or nothing.

Implementing this was a bit more effort than I liked, since Vulkan doesn't have nice helper functions for blitting YUV buffers. It *does* support copying between YUV buffers, but that requires both devices to support the same YUV formats, which is not something we could really assume.

To fix it, I added code for Vulkan compute shaders to KWin, and it now uses a shader to copy from a YUV buffer on one GPU to an RGB buffer on another. This code will be needed for the Vulkan renderer as well, so it progressed that a bit, too!

# Actually rendering on multiple GPUs
After other somewhat related refactors[^6] that simplified a few more things for this, the only thing left to do was to actually implement the multi-GPU rendering.

Instead of a single `ItemRenderer` for everything, the render backend creates one renderer per GPU. For each output, it decides which GPU to render on, and then that `ItemRenderer` is used for that output until compositing is restarted.

This will be the default in Plasma 6.9, to be released in February 2026. Extensive testing in the Plasma 6.9 beta (in January) would be appreciated!

If anything goes wrong, or you want to do a comparison, you can set the `KWIN_ENABLE_PER_GPU_RENDERING=0` environment variable to make KWin render everything on the primary GPU again.

# What's still to come
The "primary" GPU still exists, for
- Xwayland, since it doesn't have proper multi GPU support, and is very unlikely to ever gain it because of X11 protocol assumptions
- apps that can't change the GPU per window (pretty much all of them)
- KWin-internal Qt rendering

It will need a more dynamic and user friendly setting than the current automatic guess by KWin, or the static configuration with the `KWIN_DRM_DEVICES` environment variable, since you may want to change this at runtime yourself.

Perhaps more importantly, there's lots of potential to improve things on the application side. I already made a merge request for Qt to switch the GPU at runtime, following the compositor's recommendation, and I intend to look into making Qt support a different GPU per window as well[^7].

<br/>

-----

[^1]: And I did in fact verify this works with a (still very hacky) Vulkan renderer prototype!
[^2]: Also known as YCbCr
[^3]: The proprietary Nvidia driver doesn't support rendering to linear buffers with OpenGL, which is a requirement to share buffers efficiently between GPUs from different vendors (or GPU generations). On lots of other hardware you also *want to* use Vulkan for better performance with these copies though
[^4]: Uniforms are parameters that can be passed to a shader, in our case things like "progress" and "brightness"
[^5]: Well, the more common protocol uses that. There exists a way older protocol based on drm_fence, but it only found use in the embedded space afaik
[^6]: Mostly for the Vulkan renderer. I'll make another post for that soon™
[^7]: This will probably be rather challenging, but it doesn't look impossible either
[^8]: This includes direct scanout, so QtQuick effects get presented with less overhead in most cases
