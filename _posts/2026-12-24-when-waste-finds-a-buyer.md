---
layout: post
title: "Industrial Symbiosis: When Does Waste Find a Buyer? A GIS Circular Economy Simulation"
author: Paul Saves
about_work: "Paper: AAMAS, May 2026"
section: Complex Systems
date: 2026-12-24 15:30:00 +0100
description: "One firm's waste can be another firm's raw material, but such exchanges rarely appear on their own. A simulated market with learning sellers shows what helps them emerge."
next_post: do-agents-follow-the-rules-we-write
next_why: "Learning agents again, this time sharing a fishery under rules."
---

One factory's waste can be another factory's raw material. This is *industrial symbiosis*, a building block of the circular economy. Yet it rarely emerges on its own. Why?

This is the question of a paper led by **Matthieu Mastio**, with Benoit Gaudou, Nicolas Verstaevel and me, and of its open-source simulator, [MASTIO](https://github.com/matthieu-mastio/MASTIO).

## A market where sellers learn

Some firms have a byproduct to sell, others need it. Transport and landfill both cost money. Sellers learn by trial and error what to charge, and buyers pick the best offer. The simulator runs on real geographic data (GIS) or on virtual territories.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/symbiosis-toulouse-map.webp' | relative_url }}" alt="Map of the Toulouse area with its road network. Red squares are sellers and blue dots are buyers, linked by lines that are darker and thicker where they trade more." class="img-fluid rounded" width="1500" height="1096" loading="lazy">
  <figcaption class="small text-secondary mt-2">Simulated trades on a map of the Toulouse area: sellers in red, buyers in blue, thicker lines for more exchanges. Figure: Matthieu Mastio, from the MASTIO repository (MIT licence).</figcaption>
</figure>

## Neighbours matter most

In the model, the strongest factor is **density**: how many firms share the same area. In dense areas, almost everything that can be exchanged is. In sparse areas, exchanges stay limited even when landfill is expensive.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/symbiosis-disposal-density.webp' | relative_url }}" alt="Three charts, for scarcity 0.5, 1 and 2, of the symbiosis index against the disposal cost. The index stays close to 1 at high density, rises steadily with the disposal cost at medium density, and remains below 0.5 at low density." class="img-fluid rounded" width="1600" height="500" loading="lazy">
  <figcaption class="small text-secondary mt-2">Share of possible exchanges that take place (1 = all) as landfill becomes more expensive. Darker lines are denser territories; scarcity is demand divided by supply. Figure: Matthieu Mastio et al., from the paper (CC BY 4.0).</figcaption>
</figure>

## Sometimes, sellers pay

When a byproduct is abundant, firms are close together and landfill is costly, the price can fall below zero: sellers pay to have their waste taken away.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/symbiosis-price.webp' | relative_url }}" alt="Three charts, for scarcity 0.5, 1 and 2, of the exchange price against the disposal cost. With abundant byproducts and high density, the price falls from about 60 to about minus 90. When the byproduct is scarce, it stays fairly close to the market price." class="img-fluid rounded" width="1600" height="500" loading="lazy">
  <figcaption class="small text-secondary mt-2">Average exchange price as landfill becomes more expensive (the outside market price is 100). Figure: Matthieu Mastio et al., from the paper (CC BY 4.0).</figcaption>
</figure>

## What to remember

Density is hard to change by policy. In the model, two other levers help: **cheaper transport** and **more expensive landfill**.

The model is deliberately simple: one byproduct, and results obtained on virtual territories. It compares mechanisms; it does not predict what a real industrial area will do.

---

**Reference:** M. Mastio, P. Saves, B. Gaudou, and N. Verstaevel, "Adaptive Agents in Spatial Double-Auction Markets: Modeling the Emergence of Industrial Symbiosis," *Proc. AAMAS 2026*, Paphos, Cyprus, 2026. [DOI](https://doi.org/10.65109/EXII2056) · [arXiv](https://arxiv.org/abs/2512.17979). A French version received the Best Paper Award at [JFSMA 2026](https://hal.science/hal-05678237).
