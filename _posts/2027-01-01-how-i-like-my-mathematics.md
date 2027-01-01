---
layout: post
title: "Another Roof, Another Proof: How I Like My Mathematics"
author: Paul Saves
about_work: "Personal note"
section: Epistemology and Open Science
date: 2027-01-01 00:30:00 +0100
description: "Problems first, proofs that build, and fractions whenever possible: a few personal preferences, with two small examples."
next_post: a-triangle-inequality-in-one-line
next_why: "The same distance, this time with angles."
---

Mathematicians rarely state their tastes. Here are mine. They are preferences, not theorems.

**Problems first.** I start from a concrete question, and I want the answer to end up as software that others can use. The French tradition I grew up with often goes the other way, from structures down to examples. I admire it, but it is not how I work.

**Mathematics is collective.** Paul Erdős travelled from one coauthor to the next. My version: new journeys, new coauthors.

**I prefer proofs that build.** An existence proof is just as certain as a construction, but it tells us less. Erdős's probabilistic method is beautiful, and it often shows that an object exists without saying which one. When I can, I want the object itself.

**I prefer fractions to real numbers.** A computer only handles finitely many digits, so I like arguments that can be checked exactly. Here are two examples from this blog.

## Three correlations

[Our categorical kernel]({% post_url 2026-12-26-teaching-gaussian-processes-about-categories %}) cannot produce the correlations 0.9, 0.9 and 0.65, although they are perfectly valid together. The reason fits in one line:

<p class="text-center"><strong>0.65 &lt; 0.9⁴ = 0.6561</strong></p>

## A distance without angles

Square the [chordal distance]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}) between two numbers and the roots disappear:

<p class="text-center"><strong>s(a, b) = (a − b)² / ( (1 + a²)(1 + b²) )</strong></p>

Norman Wildberger calls this the *spread* between two lines, here the lines of slopes a and b. I cite his work in my [Ph.D. thesis](https://hal.science/tel-04439128), where this algebraic distance makes a kernel numerically more stable. If a and b are fractions, so is s. For three lines, the three spreads satisfy

<p class="text-center"><strong>(s₁ + s₂ + s₃)² − 2(s₁² + s₂² + s₃²) = 4 s₁s₂s₃ ≥ 0</strong></p>

By Heron's formula, this gives the triangle inequality, with no sine in sight.

## Not dogmatic

My own models use exponentials, square roots and Gaussian processes, which leave the fractions at once. So I am a constructivist by taste, and a finitist in practice: real numbers are fine, as long as I can compute them and control the error.

What I build, I want others to be able to check.

---

**Reference:** N. Wildberger, "A rational approach to trigonometry," *Math Horizons*, vol. 15, no. 2, pp. 16–20, 2007. [DOI](https://doi.org/10.1080/10724117.2007.11974738)
