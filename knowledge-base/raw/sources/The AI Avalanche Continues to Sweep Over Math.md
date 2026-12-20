---
title: "The AI Avalanche Continues to Sweep Over Math"
source: "https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/?utm_source=substack&utm_medium=email"
author:
  - "[[Konstantin Kakaes]]"
published: 2026-12-11
created: 2026-12-20
description: "Since the start of December, AI models have resolved major open questions in analysis, topology, algebraic geometry, and number theory."
tags:
  - "clippings"
---
![](https://www.quantamagazine.org/wp-content/uploads/2026/12/Math-dominoes-cr.Mark-Belan-Lede-scaled.webp)

## Introduction

In the vast world of mathematics, it now feels as if anything could happen at any time. The pace of AI-generated discovery is so rapid that large companies are releasing significant results without ceremony. Instead of making announcements, both OpenAI and Anthropic frequently and quietly update online code repositories with new proofs. There are so many major results coming out in such quick succession that perhaps it feels foolish to make a big deal about any single one.

The start of December has reflected this tumultuous state of affairs.

On Wednesday, December 2, Anthropic found a [counterexample (opens a new tab)](https://github.com/anthropics/formal-math/tree/main/isp-hilbert-spaces) that settled the so-called invariant subspace problem. On December 4, [OpenAI found (opens a new tab)](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) a four-dimensional structure that’s equivalent to a sphere in one way, but not in another, disproving the smooth Poincaré conjecture in four dimensions. Then, on December 6, two mathematicians at Princeton University [announced (opens a new tab)](https://www.math.ias.edu/~bhatt/resolutions/index.html) that an anonymous person had sent them 4.5 million lines of Lean code that proved the “resolution of singularities” in several mathematical contexts, settling one of the most fundamental questions in algebraic geometry.

And a little past 6 p.m. EST on Monday, December 7, Levent Alpöge, the mathematician at Anthropic who obtained a [proof of the Riemann hypothesis](https://www.quantamagazine.org/update/169564/) last month, [announced (opens a new tab)](https://x.com/__alpoge__/status/2130080183470411888) a long series of other major results in number theory, including a proof of the famous (and controversial) “[*abc* conjecture](https://www.quantamagazine.org/titans-of-mathematics-clash-over-epic-proof-of-abc-conjecture-20180920/).” As this article went to press, Alpöge had not shared the actual proofs in question, just the statements he says he, an anonymous colleague, and the AI model Claude have proved. But given his track record, many mathematicians are taking him at his word. He said that many of these results depend on a new definition he uncovered. “It feels,” he wrote, “like finally being able to meet the integers for the first time.”

As [Max Lieblich (opens a new tab)](https://max.lieblich.us/), a mathematician at the University of Washington, told me after the result on the resolution of singularities, “Humanity is witnessing the birth of something truly remarkable, something that feels to me like an alien oracle.”

“The models are now continuously building the landscape for us to explore,” he added, “extending the maps we’ve built over the last several millennia to help us reach domains that were unimaginable even a year ago.” Lieblich believes that AI will enable people to “create things of much greater complexity and beauty with the tools we have now.”

Here are high-level explanations of some of the recent discoveries.

## Invariant Subspaces

The invariant subspace problem, according to [Terence Tao (opens a new tab)](https://www.math.ucla.edu/~tao/) of the University of California, Los Angeles, was central in the analysis of infinite-dimensional spaces in the mid-20th century. “Although in recent years the subject has shifted away from this question,” Tao told me, “the problem holds considerable historical interest as one of the basic questions in functional analysis.”

In particular, the problem asks about how mathematical spaces can be transformed — for example, how they can be rotated, sheared, or reflected. These kinds of transformations, when they take place in a finite number of dimensions, [can be represented](https://www.quantamagazine.org/the-useless-perspective-that-transformed-mathematics-20200609/) by square arrays of numbers called matrices.

5W Infographics for *Quanta Magazine*

In the example above, the original vector (the red arrow) defines a one-dimensional subspace in the plane: the line the vector points along. The matrix stretches the vector, but the new vector still lives in the same subspace. In other words, the subspace is “preserved” by the matrix.

That isn’t generally the case — as you consider matrices that define arbitrary transformations, most subspaces are *not* preserved. However, it’s long been known that even high-dimensional spaces always have some subspace (like a line or a plane) that a given matrix leaves invariant, or unchanged. As Tao put it, “Every large matrix had a simpler component buried inside of it.” (This fact is enormously useful in data analysis; a related phenomenon is what made Google’s original PageRank algorithm work.)

But what’s true in a finite number of dimensions doesn’t always hold when there are infinitely many. Mathematicians have wanted to know if analogous transformations, when applied to infinite-dimensional spaces, still leave a subspace invariant. Anthropic has now found an infinite-dimensional counterexample — a space and an operator for which no such subspace exists (except the trivial point zero, which every transformation leaves unchanged). As Tao explained, “In the end, the Anthropic-generated counterexample is surprisingly elementary; I’m still digging through the proof to fully understand it, but it seems to be a construction that does not require any advanced machinery, just a lot of persistence and experimentation with different ways to construct a potential counterexample.”

## The Smooth Poincaré Conjecture in 4D

This problem asks about the nature of spheres.

There is a lot of confusion around what mathematicians mean by spheres. Let’s dispel some of it. Most people think of a sphere as the set of all points in three dimensions that are equidistant from some central point. This is what an idealized version of the surface of the Earth or a kickball looks like. Mathematicians call it the 2-sphere because, although it “lives” in three dimensions, the surface itself has two dimensions. You can define a similar object in fewer dimensions (the 1-sphere is just a circle) or in higher dimensions (where you get 3-spheres, 4-spheres, and so on).

But mathematicians have also long thought about spheres in terms of topology, which allows you to deform objects by stretching and compressing them. In this sense, a cube or an American football is still a “sphere,” because you can squish it into a spherical shape. A doughnut is not a sphere because no matter how much you stretch or squish it, the hole at its center prevents it from looking like a sphere.

Topologists use a tool called homotopy to, in essence, count the number of holes a given shape contains. A billiard ball (with a solid interior) is “homotopy equivalent” to a point because you can squeeze the ball down to a point.

By contrast, the 2-sphere (which consists of the surface of the ball but not its interior) is *not* homotopy equivalent to a point, because however much you squeeze it, you always have to leave room for a hole in the center, and a point has no room for such a hole.

When Henri Poincaré first formulated the conjecture named after him in 1904, he posited that any four-dimensional shape that is homotopy equivalent to a 3-sphere must also be equivalent to it in another way called homeomorphic equivalence, a condition that’s tougher to satisfy.

Homeomorphic equivalence requires a consistent mathematical way of pairing points between two objects (while homotopy equivalence is more relaxed about this).

Poincaré’s original conjecture turned out to be easier to prove in higher dimensions. In 1961, Stephen Smale proved it was true for 5-spheres and above. Michael Freedman, a mathematician now at the [math-AI startup Logical Intelligence (opens a new tab)](https://logicalintelligence.com/michael-freedman), proved it for 4-spheres in 1981. But the original conjecture wasn’t settled until Grigori Perelman proved it for 3-spheres in 2003, making it the first [Millennium Prize Problem (opens a new tab)](https://www.claymath.org/millennium/poincare-conjecture/) to be solved.

Mathematicians are also interested in what happens if you put an additional requirement on your definition of equivalence: that the mapping from one shape to the other must be, in a mathematical sense, smooth. (We’ll gloss over precisely how this is defined, but it lines up with the ordinary meaning of the word.)

With this additional constraint, it turns out that in some dimensions, it’s possible to come up with shapes that are topologically equivalent to a sphere but that can’t be smoothly deformed into one. In other dimensions, it’s known that no such shapes exist. Mathematicians particularly wanted to know the answer for four-dimensional spheres, but it remained a mystery — until a few days ago.

OpenAI’s result disproves the smooth version of the Poincaré conjecture in four dimensions. It shows that there exists an exotic four-dimensional shape that is homotopy equivalent to a 4-sphere but that cannot be smoothly deformed into it. In the process of coming up with multiple proofs of this shape’s existence, the tech firm also obtained a formal proof of Freedman’s 1981 result, which reduces the proof to [logical steps that can be checked by a computer](https://www.quantamagazine.org/update/169054/). As [Kim Morrison (opens a new tab)](https://kim-em.github.io/) of the Lean Focused Research Organization wrote to me in an email: “Wow. If I’d have to pick something that I expected to be hardest to formalize in all existing maths, it might have been this.”

## Resolution of Singularities

In a broad mathematical sense, a singularity is what happens if you try and divide by zero. Consider the absolute value function, which, when graphed, looks like a V that comes to a sharp corner at zero. That means the function is, in a sense, changing infinitely fast right at zero. Such singularities are, to use a technical term, pesky. Mathematicians are interested in studying them, and even more interested in finding ways to get rid of them.

Mark Belan/ *Quanta Magazine*

One way is to look at a curve that has a singularity as a “shadow” of some higher-dimensional curve that doesn’t have one. (This is meant quite literally — it’s possible, for example, to draw a smooth curve in 3D that, when flattened down to two dimensions, looks like the absolute value function.)

In 1964, Heisuke Hironaka proved that it’s possible to find such smooth higher-dimensional curves over the real numbers and related number systems. But algebraic geometers have long sought to generalize Hironaka’s result to other mathematical settings. This problem, in its general form, Lieblich said, “was one of the biggest unsolved problems in algebraic geometry. A solution is a truly epic achievement. I thought that maybe someone would solve this during my lifetime, but I wasn’t holding my breath.”

For now, almost nobody knows who found the solution. On December 6, [János Kollár (opens a new tab)](https://web.math.princeton.edu/~kollar/) and [Bhargav Bhatt (opens a new tab)](https://www.math.ias.edu/~bhatt/) [announced (opens a new tab)](https://www.math.ias.edu/~bhatt/resolutions/index.html) that an “anonymous person” had sent them 4.5 million lines of Lean code proving that singularities can always be resolved in an enormously general context, along with a number of other related results. It took them two days to compile the code; they then released the results, along with some LLM-written papers that reverse engineer some of the mathematical arguments from the Lean code. Kollár and Bhatt know who this person is. Kollár wrote to me: “I do not understand why the anonymity, but I agreed to it, so will try to keep it.”

## One Ring To Rule Them All

In a [tweet (opens a new tab)](https://x.com/__alpoge__/status/2130080183470411888) on December 7, Alpöge announced that he and an anonymous colleague had solved at least eight important problems in number theory. He said that, “heavily using Claude,” they had found a new definition that unlocked all these results: “in number theory we all felt some such thing must be behind the scenes somewhere, but i think it’s reasonable to say it’s quite sci-fi to actually have in hand.”

![Man in a T-shirt with the emblem of the Turkish flag.](https://www.quantamagazine.org/wp-content/uploads/2026/12/LeventApoge_cr.Archives-of-the-Mathematisches-Forschungsinstitut-Oberwolfach.webp)

Shortly after using AI to prove the storied Riemann hypothesis, Levent Alpöge announced that he’d also resolved a slew of other important problems in number theory.

Archives of the Mathematisches Forschungsinstitut Oberwolfach

As of this writing, he has released 41 formal statements of theorems on his website, but not the corresponding proofs. Among them is the *abc* conjecture, which says (in a mathematically precise way) that if three integers *a*, *b*, and *c* (without common factors) satisfy the equation *a* + *b* = *c*, then it’s vanishingly rare for the product of their distinct prime factors to be small relative to *c*. The conjecture is notable for both its (relative) simplicity and its controversy. In 2012, a prominent mathematician named Shinichi Mochizuki posted an [impenetrable series of papers](https://www.quantamagazine.org/hope-rekindled-for-abc-proof-20151221/) claiming to prove the conjecture; when [experts found holes in his logic](https://www.quantamagazine.org/titans-of-mathematics-clash-over-epic-proof-of-abc-conjecture-20180920/), he refused to back down, claiming that they didn’t understand his argument. If Alpöge has indeed succeeded in finding a proof, it will close one of the more acrimonious chapters in modern number theory.

This is just one among many results Alpöge has announced. His somewhat frenetic pace has unnerved many mathematicians. Others find it inspiring. It is indisputable that math is changing. If pessimists worry that rapid-fire algorithmic brute force is displacing hard-won human mathematical insight, the optimistic case for assessing the changes is perhaps best summed up by Lieblich, who wrote to me: “In some sense, everything we see happening with AI is a triumph of mathematics itself. While it’s natural to be shocked by and afraid of the magnitude of what we are experiencing, I draw solace from the undeniable fact that the flame of human curiosity and creativity will never be extinguished.”

***Editor’s note:** December 14, 2026*  
On December 12, OpenAI [posted (opens a new tab)](https://github.com/openai/math/commit/2c4c41bc28c6b9ea621a8ca587988cfff55c269c) 12 AI-generated mathematical results, many of which overlap with the results announced by Levent Alpöge on December 7. OpenAI provided the full Lean code for some of these results, as well as some human-readable papers. Notably, OpenAI claims to have proved the *abc* conjecture as well as an “extended” version of the Riemann hypothesis that holds for all number fields, rather than just the rational numbers. The mathematical community has just begun to work through the new arguments.