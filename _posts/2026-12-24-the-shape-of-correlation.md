---
layout: post
title: "The Shape of Correlation: Meet the Elliptope"
author: Paul Saves
about_work: "Preprint, 2026"
section: Mathematics
date: 2026-12-24 10:00:00 +0100
description: "You cannot choose correlations freely. The valid ones form a beautiful rounded tetrahedron called the elliptope, and staying inside it matters for machine learning."
next_post: a-triangle-inequality-in-one-line
next_why: "Another distance that hides an angle, with a short proof."
---

Suppose A and B have a correlation of 0.9, and B and C also have a correlation of 0.9. What can the correlation between A and C be?

Not just anything: it must be **at least 0.62**. With 0.7 instead of 0.9, the guarantee disappears, and A and C may even be slightly *negatively* correlated.

Correlations constrain one another, and these constraints have a shape.

## A rounded tetrahedron

With three variables, there are three correlations: ρ₁₂, ρ₁₃ and ρ₂₃. Each lies between −1 and 1, so every triple is a point in a cube. Only some of these points correspond to a real correlation matrix. They must satisfy:

<p class="text-center"><strong>1 + 2ρ₁₂ρ₁₃ρ₂₃ − ρ₁₂² − ρ₁₃² − ρ₂₃² ≥ 0</strong></p>

The points that do form the **elliptope**:

<figure class="text-center my-4">
  <img src="{{ '/assets/img/correlation-elliptope.webp' | relative_url }}" width="1200" height="1006" class="img-fluid rounded border bg-white p-2" style="max-width: min(100%, 620px); height: auto;" alt="Three-dimensional view of the correlation elliptope: a tetrahedron with inflated, curved faces, inside the cube of correlations between minus one and one. Its four corners are marked, together with the identity matrix at the center and one example correlation matrix.">
  <figcaption class="small text-secondary mt-2">The elliptope of 3 × 3 correlation matrices. I₃, at the center, is the case with no correlation at all. Figure from the paper cited below.</figcaption>
</figure>

At its four corners, the variables are perfectly correlated or anti-correlated. On its surface, one variable is fully determined by the others. Inside are the well-behaved, positive definite matrices.

## It shrinks fast

For three variables, the elliptope fills about 62% of the cube. For four, about 18%. For five, about 2%, and for six, less than 0.1%. Pick correlations at random for a larger problem and you will almost certainly get an invalid matrix.

## Walking on a sphere

How can you move around inside such a shape without ever stepping out? By using angles. This is the **hypersphere decomposition**.

Represent each variable by a point on a sphere of radius 1, and let the correlation between two variables be the cosine of the angle between their points. Any choice of points gives a valid correlation matrix, and every valid matrix can be obtained this way.

<figure class="text-center my-4">
  <img src="{{ '/assets/img/correlation-hypersphere.webp' | relative_url }}" width="1182" height="875" class="img-fluid rounded border bg-white p-2" style="max-width: min(100%, 620px); height: auto;" alt="Three points t1, t2 and t3 on a unit sphere, joined to its center. Angles phi 21 and phi 31 separate t1 from t2 and t3, and phi 32 is the angle between the two planes they define. A straight chord joins t2 and t3.">
  <figcaption class="small text-secondary mt-2">Three variables as three points on a sphere, described by three angles. Figure adapted from the paper cited below.</figcaption>
</figure>

With three variables, two angles give two of the correlations directly: ρ₁₂ = cos φ₂₁ and ρ₁₃ = cos φ₃₁. The third angle, φ₃₂, sets the last one:

<p class="text-center"><strong>ρ₂₃ = cos φ₂₁ · cos φ₃₁ + sin φ₂₁ · sin φ₃₁ · cos φ₃₂</strong></p>

This is where the 0.62 at the start comes from. If two correlations equal 0.9, the third is 0.81 + 0.19 cos φ₃₂, which always lies between 0.62 and 1.

So the rounded shape becomes a simple box: let each angle vary between 0 and π, and you stay inside the elliptope. An angle that reaches 0 or π takes you to its surface.

## Why I care about it

Many engineering models mix numbers with choices: a length and a load, but also a material. To handle such choices, a Gaussian process can learn a correlation matrix between the options. With 12 materials, that is already 66 correlations, or 66 angles, to estimate.

One solution is to compress this matrix with Partial Least Squares (PLS), estimate a few parameters, then rebuild the full matrix. The catch is that the rebuilt matrix **can land outside the elliptope**, and the computation breaks down.

The repair I study is geometrically simple: move the matrix in a straight line towards the center, until it is safely inside. The difficulty is knowing how far to go, quickly and without erasing the correlations that were learned.

## From correlation to distance

Back to the sphere. The straight-line distance between two of its points, the orange chord in the figure, is √(2(1 − ρ)): zero for perfect correlation, and larger as the correlation decreases. This *chordal distance* turns a table of correlations into geometry. Another chordal metric is the subject of [a companion post]({% post_url 2026-12-24-a-triangle-inequality-in-one-line %}).

---

**Read the paper:** P. Saves, "Development of Partial Least Squares Regression for Correlation Matrices: Theory and Applications," preprint, 2026. [HAL](https://hal.science/hal-05835102) · [Code](https://github.com/Paul-Saves/pls-categorical-formalization)
