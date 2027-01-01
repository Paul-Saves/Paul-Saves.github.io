---
layout: post
title: "Concrete Problems and Checkable Proofs"
author: Paul Saves
about_work: "Personal note"
section: Epistemology and Open Science
date: 2027-01-01 12:00:00 +0100
description: "Concrete problems, proofs that build something, and fractions whenever I can get away with them. A personal note, with two small proofs."
next_post: a-triangle-inequality-in-one-line
next_why: "The same distance, this time with angles."
---

When I was studying mathematical engineering at INSA, there was a sentence written above the teachers' whiteboard: "In mathematics you don't understand things. You just get used to them." It is usually attributed to John von Neumann, and it has stayed with me. I got used to mathematics by computing with it and building things with it, and that has shaped what I like and what I don't.

This post is about those tastes. They are only mine, and plenty of excellent mathematicians would disagree.

## Problems, and people

Timothy Gowers once described two cultures in mathematics: some people solve problems, others build theories [1]. We need both, but I am clearly in the first group. I like to start from a concrete question, often [from another discipline]({% post_url 2026-12-24-multi-pluri-or-interdisciplinarity %}), and to end with software that someone else can use.

I also like doing mathematics with other people. Paul Erdős is the great example: he spent his life travelling from country to country and wrote with about 500 coauthors. His ideas travelled as well. The random graphs he studied with Alfréd Rényi are still a reference model for networks, and his probabilistic method is now a standard tool in computer science. On a much smaller scale, I try to follow the same rule: new journeys, new coauthors.

## Proofs that build something

The probabilistic method often shows that an object exists without telling you which one. It is a beautiful trick, and the proof is as certain as any other. Still, it leaves me a little hungry: when I can, I want to hold the object itself.

For the same reason, I am fond of arguments that only use fractions, because you can check them exactly, by hand or by computer, without rounding anything. Here are two that come from my own work.

## Three correlations

Take three materials A, B and C. Suppose the correlation is 0.9 between A and B, 0.9 between B and C, and 0.65 between A and C. This is a valid correlation matrix: its determinant is 21/2000, which is positive, and so are its smaller minors. In the language of [an earlier post]({% post_url 2026-12-24-the-shape-of-correlation %}), we are inside the elliptope.

Yet [the kernel we proposed in 2023]({% post_url 2026-12-26-teaching-gaussian-processes-about-categories %}) can never produce these three numbers. In that kernel, √(−log R) is a distance, so the triangle inequality forces the correlation between A and C to be at least 0.9⁴. Unfortunately,

<p class="text-center"><strong>0.65 &lt; 0.9⁴ = 0.6561</strong></p>

You need a logarithm to find the rule, but only a multiplication to see that it fails.

## A distance without angles

In [another post]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}), I proved the triangle inequality for the chordal distance d using angles and sines. They can be avoided. Square the distance, and the roots disappear:

<p class="text-center"><strong>s(a, b) = d(a, b)² = (a − b)² / ( (1 + a²)(1 + b²) )</strong></p>

Norman Wildberger calls this quantity the *spread* between two lines, here the lines of slopes a and b [2]. I came across his work during [my Ph.D.](https://hal.science/tel-04439128), where this distance made one of our kernels numerically more stable. If a and b are fractions, so is s, and a direct algebraic expansion gives the *triple spread identity* for any three lines:

<p class="text-center"><strong>(s₁ + s₂ + s₃)² − 2(s₁² + s₂² + s₃²) = 4 s₁s₂s₃ ≥ 0</strong></p>

Now write each s as d². The left side factors, exactly as in Heron's formula for the area of a triangle:

<p class="text-center"><strong>(d₁ + d₂ + d₃)(−d₁ + d₂ + d₃)(d₁ − d₂ + d₃)(d₁ + d₂ − d₃) ≥ 0</strong></p>

Any two of the last three factors add up to 2d₁, 2d₂ or 2d₃, which are non-negative. If one of them were negative, the other three factors (including d₁ + d₂ + d₃) would all be strictly positive, making the product strictly negative — which it is not. So all three are non-negative, and that is the triangle inequality.

## What probability is for

"Only in default of certainty do we need probability," wrote Ludwig Wittgenstein in the *Tractatus* [3, 5.156]. A few years later, Frank Ramsey described probability as a degree of belief, with one requirement: our beliefs must be consistent with each other [4].

I think of Gaussian processes in that way. Run a deterministic simulator twice and you get the same answer twice, so there is nothing random about it. The uncertainty is in our heads, and it shrinks as we run more simulations. Ramsey, by the way, is also the Ramsey of Ramsey numbers, the subject of Erdős's most famous probabilistic proof.

## In practice

None of this is a doctrine. I use exponentials, square roots and classical logic every day, and a Gaussian process leaves the world of fractions at the first step. Real numbers are fine with me, as long as I can compute them and keep the error under control.

What I care about most is that other people can check what I do. Sometimes that means a proof verified by a computer. More often it means sharing data and code that others can really use, which is [harder than it sounds]({% post_url 2026-12-24-open-is-not-enough %}).

---

**References**

[1] W. T. Gowers, "The two cultures of mathematics," in *Mathematics: Frontiers and Perspectives*, American Mathematical Society, 2000.

[2] N. Wildberger, "A rational approach to trigonometry," *Math Horizons*, vol. 15, no. 2, pp. 16–20, 2007. [DOI](https://doi.org/10.1080/10724117.2007.11974738)

[3] L. Wittgenstein, *Tractatus Logico-Philosophicus*, Kegan Paul, 1922.

[4] F. P. Ramsey, "Truth and Probability" (1926), in *The Foundations of Mathematics and Other Logical Essays*, Kegan Paul, 1931.
