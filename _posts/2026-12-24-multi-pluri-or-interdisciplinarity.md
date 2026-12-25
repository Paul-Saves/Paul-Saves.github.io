---
layout: post
title: "Multi-, Pluri- or Interdisciplinary? A Practitioner's View"
author: Paul Saves
about_work: "Paper: Bucharest, November 2026"
section: Epistemology and Open Science
date: 2026-12-24 09:00:00 +0100
description: "Multidisciplinarity, pluridisciplinarity and interdisciplinarity are not degrees of the same thing. A practical way to tell them apart, from aircraft design to agro-ecology."
next_post: intra-or-interdisciplinary
next_why: "What the literature says about working within or across disciplines."
---

Most research projects involving several fields call themselves "interdisciplinary". The word is often used interchangeably with *multidisciplinary*, *pluridisciplinary* and *transdisciplinary*, or the four are placed on a ladder, from least to most integrated.

In a paper presented at the 5th Symposium of Francophone Scientific Research in Central and Eastern Europe (Bucharest, November 2026), I argue for a different reading: these words describe **different ways of coupling models**, and one question does most of the sorting.

> What happens to each discipline's own model when the disciplines start working together?

## Multidisciplinary: the models stay closed and must agree

In aircraft design, aerodynamics and structural mechanics each have their own validated solver. Nobody rewrites the Navier–Stokes equations to please the structures team. The solvers exchange interface variables until they are consistent with one another, or until competing objectives reach a consensus or an equilibrium.

This is far from the passive juxtaposition that classical taxonomies associate with the word. In Multidisciplinary Design Optimization, it is a demanding mathematical problem.

## Pluridisciplinary: the models stay intact and a bridge connects them

Here too, each model remains unchanged, but the disciplines build something new *between* them: a shared representation that each can read in its own language. It can be an ontology, a systems-engineering graph or a surrogate model.

The hierarchical Gaussian processes of [SMT 2.0](https://github.com/SMTorg/smt) are one example. They link the disciplinary simulators that become active across different system architectures, without modifying any of them.

English usually folds this case into "multidisciplinary". French has kept a separate word for it, and I think the distinction is useful.

## Interdisciplinary: the models have to be opened

Sometimes the phenomenon sits exactly where two disciplines meet and cannot be split between them. A bridge is then no longer enough: the models themselves must be reworked.

Two examples from work I have contributed to:

- **Explainable AI for simulations.** Common attribution methods such as SHAP or LIME are often applied as if input features were independent, whereas physical inputs can be strongly correlated. Making explanations consistent with the physics means revisiting both sides.
- **Agro-ecological simulation.** In the MAELIA platform, farmers' branching decisions interact continuously with soil, water and crop dynamics. Sensitivity analysis can hardly treat the two as separate modules.

## And transdisciplinary?

I do not see transdisciplinarity as the top of the ladder. It answers another question: **who is in the loop?** Work becomes transdisciplinary when farmers, water managers, citizens or industrial operators help frame the problem, the validation rules and the decisions. That is also different from the birth of a new academic discipline, such as mechatronics or molecular biology.

## Choosing the right regime

| If… | Then consider… |
|---|---|
| each model is valid and the difficulty is making them agree | a multidisciplinary coupling |
| different specialties must align without rewriting their models | a pluridisciplinary bridge |
| the phenomenon cannot be separated at the boundary | an interdisciplinary reformulation |
| results directly inform collective or operational decisions | bringing stakeholders in (transdisciplinary) |
{: .table .table-sm .small}

None of these regimes is better than the others. A project can also move between them, for instance when a bridge that worked on paper breaks down during implementation. Opening every model is costly, and it is only worth doing when the problem requires it.

---

**Read the paper:** P. Saves, "Multidisciplinarity, Pluridisciplinarity, or Interdisciplinarity? A Practitioner's View for Complex Systems," Bucharest, 2026. [HAL (open access, CC BY 4.0)](https://hal.science/hal-05867699). It contains the formal definitions, the comparison with earlier taxonomies and the full references.
