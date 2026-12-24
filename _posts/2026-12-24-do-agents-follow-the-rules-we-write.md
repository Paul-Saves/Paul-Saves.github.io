---
layout: post
title: "Do Learning Agents Follow the Rules We Write?"
author: Paul Saves
section: Complex Systems
date: 2026-12-24 15:00:00 +0100
description: "Six simulated fishing boats learn to respect their quotas almost perfectly, and the fishery can still collapse. What this says about writing rules for learning agents."
---

Six fishing boats share one fishery. Each boat is a software agent that learns, by trial and error, when and where to fish. If the stock falls too low, it can no longer recover.

Left alone, the boats empty the sea. So we write rules. Do they work?

This is the question of a paper led by Julien Soulé, with Arthur Baudet, Nicolas Verstaevel, Benoit Gaudou and me. It borrows a distinction from Elinor Ostrom: **rules-in-form** are the ones written down, and **rules-in-use** are the ones that actually shape behaviour.

## Everyone obeys, and the fish disappear

Give each boat a seasonal quota that it cannot exceed. Compliance is perfect by construction. Yet under a conventional rule, which sets the quotas from the estimated stock, the fishery collapsed in 23% to 59% of the simulated episodes, depending on how uncertain that estimate was.

The reason is timing. The quota says *how much* to fish, not *when*. The boats took 74% to 95% of their seasonal catch in the first 10 of 50 time steps, which left a depleted stock to regrow.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/fishery-race-to-fish.webp' | relative_url }}" alt="Three panels. Left: a six-by-six grid where five of six boats are fishing six steps into a season. Middle: the fish stock declines over six seasons and falls below the collapse threshold. Right: the cumulative share of the seasonal catch rises steeply in the first 10 of 50 steps, far above a uniform catch." class="img-fluid rounded" width="1500" height="608" loading="lazy">
  <figcaption class="small text-secondary mt-2">One simulated episode under quotas. (a) Six steps into a season, most boats are already fishing. (b) The stock (blue) drops below the collapse threshold (red, dashed). (c) Most of each season's catch is taken in the first 10 steps. Figure: Julien Soulé et al., adapted from the paper.</figcaption>
</figure>

Nobody broke a rule. The rule had simply left something out.

## Two ways to repair it

- **Release the quota gradually.** With five releases per season instead of one, collapse fell from 48% to 34% of episodes, and the total catch increased.
- **Only take what grows back.** A rule based on a cautious estimate of the stock's growth led to no observed collapse. It also gave a larger catch than the conventional rule, 15.4 against 9.4 per episode, because a larger stock regrows faster.

In this model, being careful was not a sacrifice.

## A fine is compared with the alternatives

In another experiment, each pair of boats has its own zone, and boats caught fishing elsewhere may be fined. When does a fine deter?

<figure class="text-center my-4">
  <img src="{{ '/assets/img/fishery-zones-fine.webp' | relative_url }}" alt="A six-by-six fishing grid divided into three zones. Boat 2 is fishing in the zone of boats 0 and 1, and is fined for this violation." class="img-fluid rounded" style="max-width: 340px; width: 100%;" width="640" height="713" loading="lazy">
  <figcaption class="small text-secondary mt-2">Boat 2 is caught fishing in the zone of boats 0 and 1. Darker squares hold more fish. Figure: Julien Soulé et al., adapted from the paper.</figcaption>
</figure>

One could compare the gain from cheating with doing nothing. It is much more accurate to compare it with the best *legal* option. If your own zone is rich, a small fine is enough. In a larger fleet, the same fine worked less well, possibly because each boat had fewer good legal options, although we did not test that explanation.

When the fines stopped, boats that had learned to respect the zones mostly continued to do so, at least for a while. With longer training, some violations came back, and in the larger fleet almost all of them did.

## Which rule would they choose?

Some boats are large, others are small and depend more on fishing. When each boat ranks the rules knowing its own type, large and small boats disagree, and equal shares remain by default. If they must choose *without* knowing which boat they will be, they all prefer shares based on need. Among the options tested, this was also the one that left the most fish in the sea.

## What to remember

Obeying a rule and achieving its purpose are two different things. This matters beyond fishing, whenever learning agents share a limited resource such as energy or computing power.

The model is deliberately simple: one resource, at most twelve boats, and rules fixed in advance. It is not calibrated on a real fishery, and it does not evaluate real fishing policies.

---

**Reference:** J. Soulé, A. Baudet, P. Saves, N. Verstaevel, and B. Gaudou, "Do Learning Agents Follow the Rules We Write? Rules-in-Form versus Rules-in-Use in a Collapsing Commons," ICAART 2027, Valletta, Malta, to appear.
