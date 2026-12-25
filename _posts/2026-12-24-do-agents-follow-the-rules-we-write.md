---
layout: post
title: "Simulated Fisheries: Do Learning Agents Follow the Rules We Write?"
author: Paul Saves
about_work: "Paper: ICAART 2027, to appear"
section: Complex Systems
date: 2026-12-24 15:00:00 +0100
description: "Six simulated fishing boats learn to respect their quotas almost perfectly, and the fishery can still collapse. What this says about writing rules for learning agents."
next_post: when-waste-finds-a-buyer
next_why: "Learning agents again, this time trading waste on a market."
---

Six fishing boats share one fishery. Each is a software agent that learns, by trial and error, when and where to fish. Left alone, they empty the sea. So we write rules. Do they work?

This is the question of a paper led by **Julien Soulé**, with Arthur Baudet, Nicolas Verstaevel, Benoit Gaudou and me. It borrows a distinction from Elinor Ostrom: *rules-in-form* are written down, *rules-in-use* actually shape behaviour.

## Everyone obeys, and the fish disappear

Give each boat a seasonal quota that it cannot exceed. Under a conventional rule, the fishery still collapsed in 23% to 59% of the simulated episodes, depending on how uncertain the stock estimate was.

A main reason is timing. The quota says *how much* to fish, not *when*. The boats took most of their catch in the first 10 of 50 time steps, which left a depleted stock to regrow.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/fishery-race-to-fish.webp' | relative_url }}" alt="Three panels. Left: a six-by-six grid where five of six boats are fishing six steps into a season. Middle: the fish stock declines over six seasons and falls below the collapse threshold. Right: the cumulative share of the seasonal catch rises steeply in the first 10 of 50 steps, far above a uniform catch." class="img-fluid rounded" width="1500" height="608" loading="lazy">
  <figcaption class="small text-secondary mt-2">One simulated episode under quotas. (a) Six steps into a season, most boats are already fishing. (b) The stock (blue) drops below the collapse threshold (red, dashed). (c) Most of each season's catch is taken in the first 10 steps. Figure: Julien Soulé et al., adapted from the paper.</figcaption>
</figure>

Releasing the quota gradually reduced the risk. A rule that only takes what is expected to grow back did better: no observed collapse, and a larger catch, because a larger stock regrows faster.

## A fine is compared with the alternatives

In another experiment, boats have their own zones and may be fined for fishing elsewhere. The fine deters best when there is a good *legal* option: what matters is not the gain from cheating compared with doing nothing, but compared with fishing at home.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/fishery-zones-fine.webp' | relative_url }}" alt="A six-by-six fishing grid divided into three zones. Boat 2 is fishing in the zone of boats 0 and 1, and is fined for this violation." class="img-fluid rounded" style="max-width: 340px; width: 100%;" width="640" height="713" loading="lazy">
  <figcaption class="small text-secondary mt-2">Boat 2 is caught fishing in the zone of boats 0 and 1. Darker squares hold more fish. Figure: Julien Soulé et al., adapted from the paper.</figcaption>
</figure>

## What to remember

Obeying a rule and achieving its purpose are two different things. This matters whenever learning agents share a limited resource, such as energy or computing power.

The model is deliberately simple. It is not calibrated on a real fishery and does not evaluate real fishing policies.

---

**Reference:** J. Soulé, A. Baudet, P. Saves, N. Verstaevel, and B. Gaudou, "Do Learning Agents Follow the Rules We Write? Rules-in-Form versus Rules-in-Use in a Collapsing Commons," ICAART 2027, Valletta, Malta, to appear.
