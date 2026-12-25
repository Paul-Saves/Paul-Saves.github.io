---
layout: post
title: "Open Is Not Enough: Six Disciplines Talk About Sharing Data and Code"
author: Paul Saves
about_work: "Round table: Toulouse, March 2026"
section: Epistemology and Open Science
date: 2026-12-24 12:00:00 +0100
description: "What epidemiology, economics, physics, ecology, computer science and applied mathematics have in common when they share data and code, and why open does not mean reusable."
next_post: intra-or-interdisciplinary
next_why: "Six disciplines around a table: what does working across disciplines mean?"
---

Put a dataset online, add a link to the paper, and the job is done. Or is it?

In March 2026, I took part in a round table in Toulouse on how research communities share their publications, data and code. Around the table were epidemiology, economics, theoretical physics, environmental science, computer science for aeronautics, and applied mathematics. The written synthesis is available in [French](https://hal.science/hal-05707209) and in [English](https://www.researchgate.net/publication/414054071_Summary_of_the_roundtable_discussion_on_evolving_disciplinary_practices_regarding_the_sharing_and_openness_of_research_publications_data_and_code). Here is what I take from it.

## Every field has its own reason not to share

- **Epidemiology** handles sensitive health data. Consent can be withdrawn, and biological samples may then have to be destroyed.
- **Economics** tends to share at the time of publication, not before, partly for fear of being scooped. As publishing can take two to four years, the data wait too.
- **Theoretical physics** has shared code for decades, but its simulations can produce more data than anyone can easily store. Sharing the code that generates them is often the practical answer.
- **Environmental science** collects observations that can never be repeated, which is a strong reason to preserve and share them.
- **Aeronautics** works with confidential industrial data. Models and code can often be opened even when inputs and outputs cannot.

So "share everything" is not a useful rule. Opening *part* of the work is often possible, and already valuable.

## Open and FAIR are two different things

FAIR stands for Findable, Accessible, Interoperable and Reusable. It is often confused with open data, but neither implies the other:

| | FAIR | Not FAIR |
|---|---|---|
| **Open** | documented, in a standard format, free to download | a file online that nobody else can interpret |
| **Not open** | described publicly, access on request | a file on someone's laptop |
{: .table .table-sm .small}

A confidential health cohort can be very FAIR: we know that it exists, what it contains and whom to ask. An open archive with cryptic column names is not. FAIR is also a gradient rather than a label, so every step counts.

## The hard letter is the I

Interoperability came up in several fields. Two communities may use different names for the same object, or the same name for different things. In physics, even two versions of one code may struggle to exchange data.

The applied mathematics section, my own field at the table, makes the same point: access alone does not make a result reproducible. The data must also be documented, structured and aligned with shared standards.

AI tools can now help to make sense of messy datasets. The synthesis sees a risk there: if a tool can repair the data afterwards, there is less incentive to structure them properly in the first place.

## What helps in practice

- **Data papers**, which describe a dataset in its own right and give its authors something that can be cited.
- **Repositories that assign a DOI**, rather than supplementary files attached to an article.
- **Community standards**, such as Darwin Core for biodiversity data.
- **Permissive licences** for code, when reuse by industry is a goal.
- **People.** Standardising data is a profession, and researchers need data managers and engineers beside them.

The last need is recognition. Building a good dataset or maintaining a scientific code takes a lot of work, and research evaluation still rewards it too little.

---

**Read the synthesis:** F. Poupinot, A. Sauer-Avargues, M. Sibilla, L. El Khouri, A. Cambon-Thomsen, N. Coley, V. Gay, E. Lerigoleur, M. Mambrini, C. Pagetti, and P. Saves, "Synthèse de la table ronde sur l'évolution des pratiques disciplinaires autour du partage et de l'ouverture des publications, des données et des codes de la recherche," Toulouse, 2026. [French original on HAL (open access)](https://hal.science/hal-05707209) · [English version on ResearchGate](https://www.researchgate.net/publication/414054071_Summary_of_the_roundtable_discussion_on_evolving_disciplinary_practices_regarding_the_sharing_and_openness_of_research_publications_data_and_code). This post is my own reading of it, not a statement on behalf of the other authors.
