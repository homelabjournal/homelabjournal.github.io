---
description: We built our own firewall with OPNsense, my son set up a separate lab network behind it, and then he sat down at a laptop and tried to get from the lab into the house.
date: 2026-12-23
draft: true
authors: [lab]
categories: [Networking]
---

# A firewall, and a network we can break

We want to be able to break things in the lab without the rest of the family noticing. That means the lab needs its own network, with something in the middle deciding what can talk to what. So we built a firewall, my son set up the first network behind it, and then he tried to break out of it.

<!-- more -->

## The box

It's a small mini PC with four network ports, a low-power Intel chip, 8GB of memory and a 128GB SSD. It cost £332. It sits on its own shelf in the rack, with room above it for its little fan.

<figure markdown>
![A small black mini PC with a finned case on a rack shelf, two network cables plugged in and their lights on, below a switch with a fan of coloured patch leads](images/firewall-in-the-rack.jpg){ loading=lazy }
<figcaption>The firewall on its shelf under the switch. Two cables: one to the router, one to the switch.</figcaption>
</figure>

It runs **OPNsense**, which is free, open source and gets updates every couple of weeks. The other thing that sold me on it is that it has a proper API, so the rules can be written as code later on. More on that further down.

We installed it together from a USB stick. Two things to know if you try it:

- **Set the root password straight away.** Our version's installer never asked for one, so it was still on the default that's printed in the manual.
- **Check the clock.** Ours was 8 hours out until we set the time zone.

## One switch, separate networks

The lab doesn't have its own switch or its own cables. It uses **VLANs**, which let one switch carry several networks that can't see each other. You tell the switch which network each port belongs to, and anything plugged into that port is on that network and no other.

One cable runs from the switch to the firewall and carries all of them, with every packet labelled so the firewall knows which network it came from. To get from one network to another you have to go through the firewall, and the firewall has rules.

My son set all of this up, on the firewall and then on the switch. The lab got one wall socket to start with.

## The rules

Rules are read from top to bottom and the first match wins, so the order matters. The lab's list is short:

1. The lab can ask [Pi-hole](pi-hole-on-a-2012-raspberry-pi.md) to look up names.
2. If Pi-hole is down, it can ask the firewall instead.
3. The lab **can't** reach any private address, and every attempt gets logged.
4. Anything else is the internet, and that's allowed.

**Rule 3 wasn't like that in our plan.** The plan blocked the family network and the other lab networks, each by its own address range. That sounds right, but it missed one: the firewall has a spare port for getting back in if we lock ourselves out, and that port has its own small network. The lab would have been able to open the firewall's own login page. Now there's one rule that blocks every private range there is, so we don't have to remember to add the next one.

## Trying to break in

Then the fun bit. My son plugged a laptop into the lab socket and tried to get into the house.

The internet worked, which was the first half of the test. After that he tried to ping the router, then the NAS, then open the NAS's web page. All of them just hung and timed out. The firewall drops the traffic without replying, so from the laptop it looks like there's nothing there at all.

On the firewall there's a live log, and there were his own attempts coming up in red, each one naming the rule that had stopped it.

## The test that didn't work

The last check was that Pi-hole still blocked adverts from the lab. We looked up a well-known advertising domain, expecting it to be blocked, and it came back with a perfectly good Google address.

It did the same from the Mac on the family network, so it wasn't the firewall. Pi-hole was fine as well, with nearly 600,000 domains on its lists. The list we use just leaves that domain alone, most likely because blocking it breaks links in shopping sites and emails. We picked a different domain that is on the list, and that was blocked straight away.

I did think about adding more lists, but decided against it. What we've got catches plenty, and every extra list is another chance of somebody's website not working.

## A second network, for the servers

A few weeks later I added another network on my own, this one for servers. The Raspberry Pi cluster is going on it when the Pis arrive.

It works the same way as the lab, with one difference: the servers are allowed to reach the NAS, because that's where they'll keep their files. Everything else in the house is still blocked.

The rules for this one weren't clicked in by hand. By then the firewall's rules had been moved into code, written with Claude, so a change gets written down, checked with a dry run that shows exactly what it would do, and only then applied. The first dry run, before I'd changed anything, came back with zero changes, which meant the code matched the real firewall. It deserves a post of its own.

## Where it's up to

The lab and the servers each have their own network. The lab can reach the internet and Pi-hole, and nothing else in the house. The family network wasn't touched at any point, so if it had all gone wrong we could have pulled out one cable and nobody would have known.

Next for the firewall is the big one, moving the whole house behind it. That needs an evening when nobody minds the internet going off, so it'll have to be picked carefully...

## What it cost

£332 for the firewall. The switch could already do VLANs, and OPNsense is free.

That's a lot more than it would have been not long ago. Memory and SSD prices have shot up over the past year, mostly because AI data centres are buying so much of it, and small PCs like this one have gone up with them. The box I picked first was £272 with twice the memory and storage, and by the time I came to buy, its price had roughly doubled. Similar new ones were £450 or more, so £332 for a smaller one was the best I could find. 8GB is plenty for a firewall anyway.
