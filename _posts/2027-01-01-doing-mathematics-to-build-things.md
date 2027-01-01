---
layout: post
title: "Doing Mathematics to Build Things"
author: Paul Saves
about_work: "Personal note"
section: Epistemology and Open Science
featured: true
date: 2027-01-01 12:00:00 +0100
description: "Concrete problems, constructive proofs, exact arithmetic, and why probability belongs in deterministic simulations. A personal note tying together several threads of this blog."
next_post: a-triangle-inequality-in-one-line
next_why: "The same chordal distance, proved with angles and verified in Lean 4."
---

When I was studying mathematical engineering at INSA, a sentence was written above the teachers' whiteboard: "In mathematics you don't understand things. You just get used to them." Usually attributed to John von Neumann, it has stayed with me. I got used to mathematics by computing with it and building things with it, and that habit has shaped what I look for in a problem, in a proof, and in a model.

This note is about those tastes. They are only mine, and plenty of excellent mathematicians would disagree.

## Problems, and people

Timothy Gowers once described two cultures in mathematics: problem-solvers and theory-builders [1]. Mathematics needs both, but I clearly belong to the first group. I like to start from a concrete question, often [at the border between disciplines]({% post_url 2026-12-24-multi-pluri-or-interdisciplinarity %}), such as simulating [industrial symbiosis markets]({% post_url 2026-12-24-when-waste-finds-a-buyer %}), or testing [rules for learning agents]({% post_url 2026-12-24-do-agents-follow-the-rules-we-write %}). And I like to end with software that someone else can actually run.

Working on concrete questions across fields also means doing mathematics with other people. Paul Erdős is the great archetype: living by the motto "another roof, another proof", he travelled continuously and wrote with roughly 500 coauthors. His ideas travelled just as far, from the random graphs he studied with Alfréd Rényi to his probabilistic method, now a staple of computer science. On a much smaller scale, I try to follow the same rule: new journeys, new coauthors.

Yet it is precisely Erdős's probabilistic method that brings out my second instinct about mathematics.

## Constructive proofs and exact arithmetic

The probabilistic method often proves that an object exists without putting it in your hands. It is a brilliant idea, and the proof is as certain as any other. Still, it leaves me slightly hungry: whenever I can, I want a construction I can compute with.

That is also why Norman Wildberger's work [2] has made me think a great deal. I do not share his rejection of the real numbers, but it raises a refreshing question for an applied mathematician: *how far can we push geometry and algebra using only exact rational arithmetic, before calling on square roots, angles, or transcendental functions?* When an argument stays in the world of fractions, you can check every step exactly, by hand or by computer, without rounding anything.

Working with computers makes this more than a matter of taste. A computer does not handle real numbers: it has a finite set of floating-point numbers, all of them fractions, and it rounds after almost every operation. The usual rules of algebra do not survive. In standard double precision, (0.1 + 0.2) + 0.3 and 0.1 + (0.2 + 0.3) give two different results. So a correlation matrix that is valid on paper can stop being valid once it is computed. In Gaussian processes, the usual remedy is to add a tiny number to the diagonal, called a *nugget*. It works well, but it is a repair, and I like to know which parts of an argument do not depend on rounding at all.

The squared exponential kernel is a good example. In 1938, Isaac Schoenberg showed that exp(−t d²) gives a valid correlation for every t > 0 exactly when d is a distance between points of a Euclidean space, possibly of infinite dimension [3]. So on paper, this kernel is always valid. On a computer, it is another story. Take 20 evenly spaced points on [0, 1] and a length scale of 0.5: the condition number of the matrix is more than 10³¹, far beyond the 10¹⁶ that double precision can handle, and without a nugget the Cholesky factorization fails. With a Matérn 5/2 kernel and the same points, it is about 10⁶, and everything works. This is why I avoid the squared exponential in practice, even though it is still the default in our own toolbox, SMT.

Two small proofs from my own work show what happens when you follow that instinct.

## Three correlations, checked by one multiplication

Take three materials A, B and C with correlations 0.9 between A and B, 0.9 between B and C, and 0.65 between A and C. This is a valid correlation matrix: its determinant is exactly 21/2000, which is positive, and so are its leading minors. In the geometry of [the correlation elliptope]({% post_url 2026-12-24-the-shape-of-correlation %}), the point sits safely inside.

Yet [the exponential kernel we proposed in 2023]({% post_url 2026-12-26-teaching-gaussian-processes-about-categories %}) can never produce these three numbers. This is Schoenberg's theorem at work: in that kernel, √(−log R) must be a Euclidean distance, so the triangle inequality forces the correlation between A and C to be at least 0.9⁴. Unfortunately,

<p class="text-center"><strong>0.65 &lt; 0.9⁴ = 0.6561</strong></p>

You need a logarithm to uncover the obstruction, but only one exact multiplication to see that it fails.

Sometimes, you can go one step further and remove the angles and roots from the proof itself, not just from the final check.

## A distance without angles

In [a companion post]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}), I proved the triangle inequality for the chordal distance d(a, b) = &#124;a − b&#124; / (√(1 + a²) · √(1 + b²)) by rewriting numbers as tangents of angles, and had the proof verified in Lean 4.

Following Wildberger's *rational trigonometry* [2], both the angles and the square roots disappear as soon as you square the distance:

<p class="text-center"><strong>s(a, b) = d(a, b)² = (a − b)² / ( (1 + a²)(1 + b²) )</strong></p>

Wildberger calls this quantity the *spread* between two lines, here the lines of slopes a and b. I came across his work during [my Ph.D.](https://hal.science/tel-04439128), where this algebraic distance made one of our kernels numerically more stable. If a and b are fractions, so is s, and a direct algebraic expansion gives the *triple spread identity* for any three lines:

<p class="text-center"><strong>(s₁ + s₂ + s₃)² − 2(s₁² + s₂² + s₃²) = 4 s₁s₂s₃ ≥ 0</strong></p>

Write each s as d², and the left-hand side factors exactly like Heron's formula for the area of a triangle:

<p class="text-center"><strong>(d₁ + d₂ + d₃)(−d₁ + d₂ + d₃)(d₁ − d₂ + d₃)(d₁ + d₂ − d₃) ≥ 0</strong></p>

Any two of the last three factors add up to 2d₁, 2d₂ or 2d₃, which are non-negative. If one of them were negative, the other three factors (including d₁ + d₂ + d₃) would all be strictly positive, making the product strictly negative, which it is not. So all three are non-negative, and that is the triangle inequality, without ever drawing an angle.

Both of these examples arose while building Gaussian processes — which raises a natural question: why does someone drawn to exact, deterministic constructions spend so much time on probability?

## What probability is for

"Only in default of certainty do we need probability," wrote Ludwig Wittgenstein in the *Tractatus* [4, 5.156]. A few years later, Frank Ramsey, who had helped translate the *Tractatus* into English as a teenager, defined probability as a degree of belief, subject to one demand: our beliefs must be consistent with one another [5].

That is exactly how I think about Gaussian processes. Run a deterministic simulator twice and you get the same answer twice; nothing in the underlying system is random. The uncertainty lives in our incomplete knowledge of a slow simulator, and it shrinks as we run more evaluations.

He is also the Ramsey of Ramsey numbers, the subject of Erdős's most famous probabilistic proof.

## In practice: mathematics others can check

None of these tastes is a doctrine. I use exponentials, square roots and classical logic every day, and a Gaussian process leaves the world of fractions on its very first line. Real numbers are fine with me, as long as I can compute them and keep the approximation error under control.

What ties all this together is one simple requirement: other people should be able to check what I did. Sometimes that means a [machine-checked proof in Lean 4]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}), sometimes a one-line counterexample like `0.65 < 0.6561`, and most often sharing code and data that others can genuinely reuse. As six disciplines reminded us in Toulouse, that is [much harder than putting files online]({% post_url 2026-12-24-open-is-not-enough %}).

---

**References**

[1] W. T. Gowers, "The two cultures of mathematics," in *Mathematics: Frontiers and Perspectives*, American Mathematical Society, 2000.

[2] N. Wildberger, "A rational approach to trigonometry," *Math Horizons*, vol. 15, no. 2, pp. 16–20, 2007. [DOI](https://doi.org/10.1080/10724117.2007.11974738)

[3] I. J. Schoenberg, "Metric spaces and positive definite functions," *Transactions of the American Mathematical Society*, vol. 44, pp. 522–536, 1938. [DOI](https://doi.org/10.1090/S0002-9947-1938-1501980-0)

[4] L. Wittgenstein, *Tractatus Logico-Philosophicus*, Kegan Paul, 1922.

[5] F. P. Ramsey, "Truth and Probability" (1926), in *The Foundations of Mathematics and Other Logical Essays*, Kegan Paul, 1931.
