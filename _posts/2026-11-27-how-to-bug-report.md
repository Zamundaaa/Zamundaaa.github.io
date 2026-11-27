---
layout: post
title: "How to: Make a useful bug report"
date: 2026-11-27 23:19 +0100
categories: KDE
---

My initial motivation for writing this was a need to vent about LLM-generated bug reports... but that doesn't really help anyone, so let's see how we can do better instead!

This is primarily about KDE bug reports, but it applies pretty universally outside of KDE, too.

# Where does the bug report go?
Before anything else, it's important to mention that if you get this wrong, it's not a big deal! Maintainers are generally happy to tell you where to file the bug report instead if necessary, or even create bug reports for lower level components themselves directly.

If the problem is new, check for recent updates. If for example you recently updated graphics drivers or the kernel and are hitting some graphical problem, the [bug tracker of your graphics vendor](https://invent.kde.org/plasma/kwin/-/wikis/Graphics-driver-bug-trackers) is a good place to start.

If the problem has been around for a while and you're not sure where to file it, it's best to ask for help from your distribution.

For KDE's bugzilla specifically, there's also the "I don't know" option when you [create a bug report](https://bugs.kde.org/enter_bug.cgi). If you're not sure which KDE component is the problem, file it there and someone else hopefully knows where it belongs.

If you're on some LTS distribution or Debian, file the bug report with them first. Since they often don't ship bugfix updates and instead pick individual patches to backport, the bug report likely isn't useful upstream - and if it is, they'll tell you.

# Before you open a bug report
Search the existing ones! If you're lucky, someone already filed a bug report that you can just add your information to.

Don't re-open bug reports that were closed a while ago though, opening a new bug report is better in that case.

# The content
There's a recent trend to let an LLM gather information from your system and write the bug report for you[^3]. Don't do that! It's likely to get your bug report closed and/or ignored.

Besides the practical matter of LLM text usually being overly verbose, including hallucinated nonsense about technical details, and being annoying to read[^1], you're asking another *person* to spend their time on your problem. You should ask that as another *person,* not as a meat proxy for an LLM![^2]

Instead, describe your problem in a few human-written sentences, and follow the bug report template of the project (if it exists). For system information, you can just copy the output of `kinfo` instead of typing it out yourself.

# Additional information
One thing you *can* use an LLM for is to find out what kind of logs and additional information might be helpful for your issue, and attach that (as a file for each) to the bug report right away. This can save some time and be super helpful in solving the issue more quickly.

For example when it comes to bug reports about graphical things and displays in KWin, the output of
- `qdbus org.kde.KWin /KWin supportInformation`
- `drm_info`
- `eglinfo`
- `vulkaninfo`

can be rather useful. You can create a file for each by putting `> file.log` next to the command (pick a more useful file name though).

If it's a visual problem, attach a screenshot, or in the rare case it's not visible on screenshots, a picture of the screen.


If you're unsure, you don't need to attach anything. We'll ask for the information we need.

# Logs
If you can, get log output of the relevant component after triggering the bug. Often there's helpful warnings in there.

Unless you're an absolute expert in the matter, do *not* just attach the part you think might be relevant, but attach the full log (of the current boot). The context can be really important!

If you're concerned about exposing personal information, `journalctl` has the `--no-hostname` flag, and you can manually search for names and such in the file before uploading it.

To make the logs even more helpful, you can also look for ways to enable more verbose debug logging. To do that for KWin for example, you just add `QT_LOGGING_RULES=kwin_*.debug=true` to /etc/environment and reboot.

# TL;DR
If you take anything away from this,
- don't paste LLM output
- keep it short
- follow the bug report template

-----
[^1]: This part *might* get better over time, but I don't know how much the problem lies intrinsically with LLMs, and how much it's people doing bad prompts. Probably a mix of both...
[^2]: This might be the biggest problem I have with the recent flood of LLM bug reports. While I thankfully get paid to work on KDE, my motivation to go through bug reports is still primarily based on helping people. If you can't even be bothered to write a few sentences yourself, I also can't be bothered to lift a single finger to help you. Mini-rant over!
[^3]: I'd like to think the vast majority of people doing this don't even do it with bad intentions, but genuinely believe the LLM does a better job at bug reporting than them. I don't know if that should make me feel better or even more sad for the state of this world though.
