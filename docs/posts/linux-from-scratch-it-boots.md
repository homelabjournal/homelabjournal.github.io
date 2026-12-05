---
description: I built a complete Linux system from source code with the Linux From Scratch book, about 80 packages compiled one at a time, and on the fourth day it booted on its own.
date: 2026-12-07
authors: [lab]
categories: [Foundations]
---

# Linux From Scratch: it boots

Linux From Scratch is a free book that shows you how to build a complete Linux system from source code: the compiler, the C library, the shell, the kernel and everything in between, compiled one package at a time. I expected it to take weeks of evenings. On the old desktop, it booted on the fourth day.

<!-- more -->

## Why bother

I'd wanted to do LFS for years and never made the time. The old desktop sitting there with nothing to do was what finally got me started.

You can install a normal Linux in twenty minutes, so why build one by hand? Because every distribution hides the interesting part. Building LFS means meeting every piece of a working system: what each package does, why it has to be built in a particular order, and what breaks when you get it wrong. The book explains the "why" of every step, and that's the point. It's a learning project as much as a build.

## How it works

You can't build a Linux system with nothing, so the book starts from a "host": an ordinary Linux, in my case Fedora Server on [the old desktop](the-old-desktop-gets-a-new-job.md). From there it goes in stages:

1. **A cross-compiler.** First you build a compiler that runs on the host but makes programs for the new system, so nothing from the host can leak in.
2. **Temporary tools.** With it, you build just enough of the basics (a shell, the core commands, a few more) to stand up on their own.
3. **Into the chroot.** Then you step inside the new system, where only the programs you've built exist and the host can't be seen.
4. **The real thing.** Inside, you build the final system properly, about 80 packages, each one tested.
5. **Make it bootable.** Settings, a kernel, a boot loader, and a reboot.

The book has its own unit of time, the **SBU**: how long one particular package takes to build on your machine. Every other package is given as a multiple of it. On the old desktop, with its 8 threads, one SBU came out at **1 minute 16 seconds**.

## Four days

**Day one** went much faster than expected. With every package downloaded and checked (106 files, 731MB), I set up the separate user the book builds as, and built the cross-compiler in an afternoon. The book's sanity checks passed exactly as it said they should. The temporary tools took about an hour and a half the same evening, and by the end of the night I was inside the chroot with a first **save point**: a compressed copy of the whole system so far, so a mistake later costs minutes rather than a day.

**Days two to four** were the final system, the bulk of the work. Each package gets built, tested and installed, and the tests are the most satisfying part. The C library ran over 6,600 tests, with one failure, the one the book says always fails inside a chroot. The compiler's tests took about four hours on their own and ran nearly half a million checks. Most failures, when there were any, turned out to be on the book's list of known ones.

**The end of day four** was the finish: settings, the kernel, the boot loader, and a second save point just before the "stripping" step, which the book warns can leave a system unusable. Then the reboot. A boot menu, the kernel, systemd starting up, and a login prompt. **It booted on its own.** Every program on it was compiled on that machine, by me.

It has a release codename too: *silverstone*.

## Optimising for this machine

Because everything is compiled here, it can be compiled for this exact processor. For the final system I used `-O2 -march=nehalem -pipe`, which tells the compiler it can use everything this 2009-era Xeon supports, plus a linker setting that stops programs loading libraries they don't actually use. The three packages everything else depends on (the C library, the compiler and the linker tools) kept the book's own settings. Custom flags there are the classic way to end up with a system that's subtly broken.

I didn't go for `-O3` across the board. It makes bigger code, and on an old chip with small caches that can just as easily be slower. Rather than guess, the plan is to measure it properly later, one package at a time, built both ways and raced against each other.

## Things that bit me

Most of the trouble was nothing to do with Linux and everything to do with typing commands into the wrong place.

**Building as the wrong user.** One build ran in the wrong terminal, as my own user instead of the special build user, so it quietly made an ordinary compiler instead of the cross-compiler. It failed at the install step, because the build user's folders were protected. The lesson stuck: one terminal per user, and check the prompt before every paste.

**A password prompt that ate the rest.** Pasting a block that included a command asking for a password swallowed every line after it. Anything that asks for a password now goes on its own line.

**Pasting the output back in.** At one point the output of a command got pasted back into the root shell by mistake. Some of its lines happened to be valid commands, and they emptied ten time-zone files, including the one for the UK. Nobody noticed until two days later, when Python's tests failed on them. Rebuilding them was easy once I knew. Finding it took some digging.

**A package that never installed.** OpenSSL looked fine on the night, but a paste carried on past a failed step, and it never actually installed. That only came to light when Python couldn't find it the next day. It got rebuilt one step at a time, checking each one.

**The compiler that wouldn't build.** The final GCC failed with hundreds of baffling errors. The cause was a known bug in the old copy of Gawk (a text-processing tool) from the temporary tools. The book builds a fresh Gawk just before GCC for exactly that reason, and that step had been skipped.

## How I did it

I worked through the book with Claude alongside, chapter by chapter: what each package is for, what its commands do, and what a test failure means. It wasn't always right. It once said a step wasn't in my version of the book, when the page I had open was from a newer edition, and the skipped Gawk was its slip too. Checking against the book itself caught both. The book is the source of truth, and the build log records every session, every mistake and every fix.

## Where it's up to

LFS now boots alongside Fedora, from one menu. Since the first boot, it has gained its first packages from *Beyond Linux From Scratch* (BLFS), the follow-on book:

- **SSH,** so I can use it from the Mac without walking to the study.
- **curl,** and the chain of libraries it needs, so LFS can now download its own source code instead of borrowing Fedora.
- **sudo,** so everyday building happens as an ordinary user, and only the install step runs as root.

The first build followed the 13.1 book exactly. Since then I've moved to the latest stable release of everything, using the development version of the book for the instructions, starting with a round of security updates this week that also took the kernel from 7.1 to 7.3.

There's a long road from here. It's mainly a server, used over SSH, but there's a desktop planned as a showpiece, with the over-the-top effects that old Linux desktops were famous for. There's also an empty second slot on the drive, ready for the next build.

## What it cost

Nothing. The book and every package in it are free.

## What's next

Either the firewall or more of BLFS, whichever happens first.
