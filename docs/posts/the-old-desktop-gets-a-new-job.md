---
description: Our old desktop from about 2009 got a used Xeon, 16GB of memory, a silent graphics card and about £60 of eBay parts, and a new job as the machine we build Linux From Scratch on.
date: 2026-11-30
authors: [lab]
categories: [Foundations]
draft: true
---

# The old desktop gets a new job

Our old desktop was still running Windows 7, with a graphics card loud enough to notice from across the room. Instead of throwing it out, I gave it a few cheap upgrades and a new job: it's now the machine we're building Linux From Scratch on, one package at a time.

<!-- more -->

This one was all me, and I forgot to take any photos before the side went back on, so the only picture is of the outside.

## What I started with

It's a tower from around 2009: an Asus board with an Intel i5-750, 4GB of memory, a loud Radeon graphics card, and a huge tower cooler left over from overclocking days. The board's own network port died years ago, so it already had a network card added. Three drives were inside, one of which I didn't know about until I opened it up (more on that below).

Before anything else, everything worth keeping came off its drives and onto the NAS. That was part of the [documents round-up](documents-7000-files-down-to-540.md), so every drive was clear to wipe.

## Why this machine

Linux From Scratch (LFS) is a free book that walks you through building a complete Linux system from source code: the compiler, the C library, the shell, the kernel, every package, by hand. It takes weeks of evenings and a lot of compiling, so it wants a machine that can sit there building without being in anyone's way. An old desktop with plenty of cores is ideal, and this one only needed a little help.

## The upgrades

The rule was to spend about £60 on used parts from eBay and stop there.

- **A Xeon X3470 in place of the i5-750.** It's a server chip for the same socket: 4 cores and 8 threads instead of 4 and 4, and it uses the same power as the old chip, so the cooler and power supply could cope. Around £20.
- **16GB of memory** in place of 4GB, as four 4GB sticks. This board can't reliably use 8GB sticks, so four smaller ones it is.
- **A used Samsung 860 PRO SSD** for LFS itself. Its health report says about four years of being switched on, with around 15% of its life used.
- **A new tower cooler** in place of the old giant, which only existed for overclocking.
- **A fanless graphics card** (a GeForce GT 1030) in place of the loud Radeon. With no fan on the card, the case's own exhaust fans went back in, set low. It's much quieter.

The order mattered as much as the parts. The board's last BIOS update went on first, while the old chip was still fitted, because the new chip needs it. Then the new parts, and then **every part was tested before anything was built on it**:

- **Memory:** Memtest86+ overnight, 16GB, 0 errors.
- **The processor:** about 35°C idle, and only about 50°C after 15 minutes at full load on all 8 threads. The new cooler is doing its job.
- **All three drives:** a full health report and a long self-test each. All passed.

A build that dies because of flaky memory looks exactly like a bug in the code, so it was worth the night.

## Setting it up for Linux

A few BIOS settings matter for this job. The clock is set to UTC, which is what Linux expects. The drives run in AHCI mode, which is needed for the hot-swap bay later. Virtualisation is switched on, so it can run virtual machines too. It no longer stops at start-up if there's no keyboard plugged in, because it mostly runs without one. And it can be woken up over the network from the Mac and used from there, without walking to the study.

The board is from about 2009 and so is its coin battery. If that dies, every setting goes back to default, so **I photographed every BIOS screen** and wrote the settings down.

## Things that bit me

**A drive we didn't know about.** There was a 240GB SSD in the case nobody remembered. It became the drive that the build runs from.

**Not enough screws.** The drives had to wait a day for a screw kit to arrive.

**A USB stick that lied.** The installer download checked out fine, but the stick written from it failed the installer's own media check partway through. Writing it again a different way and reading it back to compare fixed it. Lesson: check the stick, not just the download.

**The graphics card arrived without its full-height bracket.** It's a low-profile card, and the bracket for normal-sized cases should have been in the box. It's running happily without one until a replacement arrives.

**The clock was an hour wrong in waiting.** The installer had seen Windows on the drive and assumed the hardware clock ran on UK time rather than UTC. One command fixed it, and it would otherwise have jumped an hour at the next clock change.

## Its new job

The machine now has three drives, each with a role:

- **The surprise 240GB SSD** runs Fedora Server. That's the "host": a normal, ready-made Linux that LFS gets built from. It's only scaffolding.
- **The 860 PRO** holds LFS itself, in two slots: one for the system we're building now, and a second for the next build, so a mistake never costs the working one.
- **The 1TB hard drive** holds the home folders, swap, a copy of every source package, and "save points": a snapshot of the build at each milestone, so we can go back without starting again.

We mostly use it as a server, over SSH from the Mac. A desktop for it is planned too, but as a showpiece for showing people what we built, not for everyday use.

Where the DVD drive used to be, there's now a **hot-swap bay with two drive trays**. The idea is "OS cartridges": a cheap SSD with a whole other operating system on it, slotted in and booted on the real hardware while LFS stays untouched. The old 64GB SSD from inside the PC is the first one, for Kali Linux, which is coming later as part of a hacking lab. FreeBSD, Gentoo and Haiku are on the list after that.

<figure markdown>
![The front of the PC tower, where the DVD drive used to be: a two-bay hot-swap cage with one tray pulled out and its handle open, holding a 2.5-inch SSD](images/desktop-hot-swap-bay.jpg){ loading=lazy }
<figcaption>The hot-swap bay, with the first "cartridge" half out of its tray.</figcaption>
</figure>

The parts that came out (the old chip and cooler, the 4GB of memory, the Radeon and the DVD drive) went into a labelled spares box, as drop-in backups for this board.

## How I did it

The upgrade steps were written as a runbook with Claude before any parts arrived, in the order above, with what to check at each step. Every session goes into a build log: what I did, what broke and how I fixed it. That log turned into most of this post.

## Where it's up to

The hardware has been finished since 11 November. Still to come: the full-height bracket, a new coin battery, and eventually a new power supply before it's trusted with long builds while nobody's watching.

The big news is that **LFS boots**. That's the next post.

## What it cost

About £60 on eBay for the processor, SSD and memory, around £20 for the cooler, £39 for the fanless graphics card, and about £18 for screws and a set of small screwdrivers. The hot-swap bay was £65 with delivery, for the OS cartridges later, and the drive inside the case was free.

## What's next

Linux From Scratch: building a whole Linux system from source, and the first time it booted.
