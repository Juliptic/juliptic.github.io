---
title: 'Discriminants 2'
date: 2026-12-8
author_profile: false
permalink: /posts/2026/12/discriminants2/
tags:
  - Number Theory
---

Given an extension of number fields $$L/K$$ one naturally asks what primes ramify.

We give a high level summary of the standard proof.

>Definition: Given $$L/K$$ an exntension of number fields, we have the relative sheaf of differentials $$\Omega_{L/K}$$ attached to the map of schemes $$Spec\mathcal{O}_L\to Spec\mathcal{O}_K$$. the different ideal of $$L/K$$ is $$\mathfrak{D}_{L/K} := Ann(\Omega_{L/K})$$.

We should analyze the map that we have here and attached adjectives. Since $$\mathfrak{p}\mathcal{O}_L=\mathfrak{q}_1^{e_1}\cdots \mathfrak{q}_r^{e_r}$$ our map is surjective. Its obviously finite, thus finite type, affine, integral, closed and quasi finite. The map is also flat since locally it is given by $$\mathcal{O}_{K,\mathfrak{p}}\to \mathcal{O}_{L,\mathfrak{q}}$$ for each $$\mathfrak{q}\in Spec \mathcal{O}_L$$ and these maps clearly send $$\mathfrak{p}$$ to $$\mathfrak{q}$$ thus are torsion free thus are flat since we are working in a local ring.

We see our map is relative dimension $$0$$ so our map will be smooth when $$\Omega_{L/K}$$ vanishes, which it does excatly outside of $$\mathfrak{D}_{L/K}$$. Thus our map is smooth, flat, unramified, outside of those primes. We are left with 2 questions. The first is why there are finitely many primes in this annihilator. The Second is what happens at those primes.



For the locus on which we are unramified in the algebraic geometry sense we see that we cannot have a ramification index over 1 or else by computations on the fibers we should see that we are ramified there.[Show the computation]

Finally we need to classify the points in the fiber over the ramified primes. The fiber is still finite so we get the disjoint union of points. We would like to show that one of these points is of the form $$k[x]/x^n$$. [Explain how this corresponds to the previous computation]



------
