---
layout: post
title: "Another Roof, Another Proof: How I Like My Mathematics"
author: Paul Saves
about_work: "Personal note"
section: Epistemology and Open Science
date: 2027-01-01 12:00:00 +0100
description: "My own views: problems first, proofs that build, and fractions whenever possible: a few personal preferences, with two small examples."
next_post: a-triangle-inequality-in-one-line
next_why: "The same distance, this time with angles."
---

Mathematicians have tastes, and these are mine. What follows are the personal views of Paul Saves, not results: they commit neither my coauthors nor my institutions. The two small proofs below are another matter, and anyone can check them.

I studied mathematical engineering and modelling at INSA. Above the teachers' whiteboard was a sentence usually attributed to John von Neumann: "In mathematics you don't understand things. You just get used to them." I think that is where it started: you get used to things by using them, computing them and building with them.

**Problems first.** I start from a concrete question, and I want the answer to end up as software that others can use. Timothy Gowers described two cultures in mathematics: solving problems and building theories [1]. Both are needed. I belong to the first. My view of working across disciplines, in [Multi-, Pluri- or Interdisciplinary?]({% post_url 2026-12-24-multi-pluri-or-interdisciplinarity %}), starts from the same place.

**Mathematics is collective and international.** Paul Erdős travelled from country to country and wrote with about 500 coauthors. His ideas crossed fields too: the random graphs he studied with Alfréd Rényi are still a reference model for networks, and his probabilistic method is now a standard tool in computer science. My modest version: new journeys, new coauthors.

**I prefer proofs that build.** An existence proof is just as certain as a construction, but it can tell us less. The probabilistic method is beautiful, but it often shows that an object exists without saying which one. When I can, I want the object itself.

**I prefer fractions to real numbers.** An argument that only uses fractions can be checked exactly, by hand or by computer, with no rounding. Here are two examples from this blog.

## Three correlations

Take three materials A, B and C, with correlations A–B = B–C = 0.9 and A–C = 0.65. They form a valid correlation matrix: its determinant is 21/2000, which is positive, and so are its smaller minors. In the language of [The Shape of Correlation]({% post_url 2026-12-24-the-shape-of-correlation %}), this point lies inside the elliptope.

Yet [our categorical kernel]({% post_url 2026-12-26-teaching-gaussian-processes-about-categories %}) cannot produce it. In that kernel, √(−log R) is a distance, so the triangle inequality forces the correlation A–C to be at least 0.9⁴. And

<p class="text-center"><strong>0.65 &lt; 0.9⁴ = 0.6561</strong></p>

The general rule needs a logarithm. The final check only needs fractions.

## A distance without angles

Square the [chordal distance]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}) d between two numbers and the roots disappear:

<p class="text-center"><strong>s(a, b) = d(a, b)² = (a − b)² / ( (1 + a²)(1 + b²) )</strong></p>

Norman Wildberger calls this the *spread* between two lines [2], here the lines of slopes a and b. I cite his work in my [Ph.D. thesis](https://hal.science/tel-04439128), where this algebraic distance makes a kernel numerically more stable. If a and b are fractions, so is s. For three lines, the three spreads satisfy

<p class="text-center"><strong>(s₁ + s₂ + s₃)² − 2(s₁² + s₂² + s₃²) = 4 s₁s₂s₃ ≥ 0</strong></p>

Since each s is the square of a distance d, the left side factors as in Heron's formula:

<p class="text-center"><strong>(d₁ + d₂ + d₃)(−d₁ + d₂ + d₃)(d₁ − d₂ + d₃)(d₁ + d₂ − d₃) ≥ 0</strong></p>

The last three factors add up in pairs to 2d₁, 2d₂ or 2d₃, so at most one of them can be negative, and then the product would be negative too. None is: this is the triangle inequality, with no sine in sight. The identity itself only needs fractions; the square roots come back only to name the distances.

## Probability measures what we do not know

"Only in default of certainty do we need probability," wrote Ludwig Wittgenstein in the *Tractatus* [3, 5.156]. Frank Ramsey went further: probability is a degree of belief, and beliefs must be coherent [4].

This is how I read a Gaussian process. A deterministic simulator always returns the same answer; the uncertainty is ours, and it shrinks as we learn. The same Ramsey gave his name to the numbers behind Erdős's most famous probabilistic proof.

## Not dogmatic

My own models use exponentials, square roots and Gaussian processes, which leave the fractions at once. I also use classical logic without remorse. So I am a constructivist by taste, not by doctrine, and a finitist in practice: real numbers are fine, as long as I can compute them and control the error.

What I build, I want others to be able to check. For a proof, that can mean a computer verification. For data and code, it means more than putting them online, as I discuss in [Open Is Not Enough]({% post_url 2026-12-24-open-is-not-enough %}).

---

**References**

[1] W. T. Gowers, "The two cultures of mathematics," in *Mathematics: Frontiers and Perspectives*, American Mathematical Society, 2000.

[2] N. Wildberger, "A rational approach to trigonometry," *Math Horizons*, vol. 15, no. 2, pp. 16–20, 2007. [DOI](https://doi.org/10.1080/10724117.2007.11974738)

[3] L. Wittgenstein, *Tractatus Logico-Philosophicus*, Kegan Paul, 1922.

[4] F. P. Ramsey, "Truth and Probability" (1926), in *The Foundations of Mathematics and Other Logical Essays*, Kegan Paul, 1931.
