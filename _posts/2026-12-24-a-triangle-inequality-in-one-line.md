---
layout: post
title: "A Triangle Inequality in One Line, Checked by a Computer"
author: Paul Saves
about_work: "Mathematical note, 2026"
section: Mathematics
date: 2026-12-24 11:00:00 +0100
description: "The triangle inequality for the chordal metric looks painful to prove, until you see the right angle. A short proof, formalized in Lean 4."
next_post: the-shape-of-correlation
next_why: "From one distance between two numbers to the geometry of all correlation matrices."
---

Here is a way to measure the distance between two real numbers:

<p class="text-center"><strong>d(a, b) = |a − b| / ( √(1 + a²) · √(1 + b²) )</strong></p>

It is called a **chordal metric**. Unlike the usual distance, it never exceeds 1, even when a and b are enormous: 1,000 and 1,000,000 are very close to each other.

To deserve the name "metric", it must satisfy the triangle inequality: a detour through c can never be shorter than going straight.

<p class="text-center"><strong>d(a, b) ≤ d(a, c) + d(c, b)</strong></p>

## Where it comes from

I needed this property in my Ph.D. thesis on aircraft eco-design. Appendix C introduces a kernel called *Alg-Kernel*, built on an algebraic distance, and showing that this distance is a true metric relies on the inequality above.

Attack it directly and you face three fractions full of square roots. There is a better way.

## Look at angles instead

Replace each number by an angle: write a = tan α, b = tan β and c = tan γ. Then sin α = a / √(1 + a²) and cos α = 1 / √(1 + a²), and likewise for b. The subtraction formula for the sine gives

<p class="text-center"><strong>sin(α − β) = sin α · cos β − cos α · sin β = (a − b) / ( √(1 + a²) · √(1 + b²) )</strong></p>

Take absolute values, and the distance is simply

<p class="text-center"><strong>d(a, b) = |sin(α − β)|</strong></p>

In other words, each number is the slope of a line through the origin, and the distance only depends on the angle between two lines.

## The proof

Since α − β = (α − γ) + (γ − β), all we need is that &#124;sin(u + v)&#124; ≤ &#124;sin u&#124; + &#124;sin v&#124;. And indeed:

<p class="text-center"><strong>|sin(u + v)| = |sin u · cos v + cos u · sin v| ≤ |sin u| + |sin v|</strong></p>

because a cosine never exceeds 1 in absolute value. That is the whole proof. (There is also [a proof without angles]({% post_url 2027-01-01-concrete-problems-and-checkable-proofs %}).)

## Asking a computer to check it

I also had this result formalized in [Lean 4](https://lean-lang.org/), a language in which a proof is a program and every step is verified by the machine. The formal proof was produced with the automated prover Aristotle and follows the same path. Its last step reads:

```lean
theorem chordal_triangle_ineq (a b c : ℝ) :
    |a - c| / (√(1 + a ^ 2) * √(1 + c ^ 2)) +
    |c - b| / (√(1 + c ^ 2) * √(1 + b ^ 2)) ≥
    |a - b| / (√(1 + a ^ 2) * √(1 + b ^ 2)) := by
  rw [chordal_eq_sin_arctan_diff a c, chordal_eq_sin_arctan_diff c b,
      chordal_eq_sin_arctan_diff a b]
  have h : arctan a - arctan b =
      (arctan a - arctan c) + (arctan c - arctan b) := by ring
  rw [h]
  exact abs_sin_add_le _ _
```

The first `rw` moves to angles, `h` splits the angle in two, and the last line applies the sine inequality.

The inequality is small, but a kernel rests on it. When a method relies on a mathematical property, it is worth having that property checked rather than assumed.

## Distances for more complicated objects

Real numbers are the easy case. How far apart are two designs that do not even have the same variables, such as two neural networks with different numbers of layers?

This is the question we study in a paper led by Edward Hallé-Hannan, with Charles Audet, Youssef Diouane, Sébastien Le Digabel and me. It introduces a distance for domains that mix continuous, integer and categorical variables, where some variables decide whether others exist at all. There too, the triangle inequality is a key step of the proof.

E. Hallé-Hannan, C. Audet, Y. Diouane, S. Le Digabel, and P. Saves, "A distance for mixed-variable and hierarchical domains with meta variables," *Neurocomputing*, vol. 653, art. 131208, 2025. [DOI](https://doi.org/10.1016/j.neucom.2025.131208) · [arXiv](https://arxiv.org/abs/2405.13073) · [Code](https://github.com/bbopt/graph_distance)

---

**Going further:** the self-contained [note on ResearchGate (in French)](https://www.researchgate.net/publication/417946636_Inegalite_Triangulaire_pour_la_Metrique_Cordale) and my [Ph.D. thesis](https://hal.science/tel-04439128) (Appendix C). For distances built from correlations, see [The Shape of Correlation]({% post_url 2026-12-24-the-shape-of-correlation %}).
