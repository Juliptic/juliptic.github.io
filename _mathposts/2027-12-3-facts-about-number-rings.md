---
title: 'Facts About Number Rings'
date: 2026-12-31
author_profile: false
permalink: /posts/2026/12/facts-about-number-rings/
tags:
  - Number Theory
---

We record the classical facts about basic number rings. (This post is a work in progress)

Given a number field $$K$$ its ring of integers is the integral closure of $$\mathbb{Z}$$ in $$K$$ and is denoted $$\mathcal{O}_K$$.

To calculate these rings, we used the trace and norm maps which restrict to maps $$Tr, Nm \colon \mathcal{O}_K \to \mathbb{Z}$$ and use this to control denominators. We find the following examples

>Proposition: Let $$K=\mathbb{Q}(\sqrt{D})$$ for $$D$$ squarefree, then $$\mathcal{O}_K=\mathbb{Z}[\frac{1+\sqrt{D}}{2}]$$ if $$D\equiv 1 \pmod(4)$$ and $$\mathcal{O}_K=\mathbb{Z}[\sqrt{D}]$$ otherwise. 

>Proposition: Let $$K=\mathbb{Q}(\zeta_n)$$, then $$\mathcal{O}_K=\mathbb{Z}[\zeta_n]$$.

These are the two classical examples. If you want to compute any other number ring it often is just done case by case. As an aside I had a question in my first grad course on number theory where I ended up computing the number rings of biqaudratic extensions $$\mathbb{Q}(\sqrt{n},\sqrt{m})$$. 

With regards to general properties of these rings we have the following result

>Theorem: $$\mathcal{O}_K$$  is 
>1: Noetherian
>2: Integrally Closed
>3: Dimension 1

These types of rings are called dedekind domains. We have the following result for ideals.

>Theorem: Let $$I\subset R$$ be an ideal inside $$R$$, a dedekind domain. Then $$I=\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_r^{e_r}$$ uniquely.

So every ideal factors uniquely as the product of primes. This leads us to make the following definition. 

>Definition: The class group $$Cl(\mathcal{O}_K)$$ is the group of fractional ideals modulo principal ideals. Thus any two ideals which differ by an element of $$K$$ shall be in the same class. It is an oversimplification to say that our classes all have a distinct number of generators as you can have multiple classes with two generators for example. Despite this the class group does measure the failure of all ideals being principal.

We can geometrically intepret these rings via their spectra as they are noetherian, normal, regular, integral curves over $$Spec \mathbb{Z}$$. This is enough adjectives to talk about line bundles on this curve. We see that fractional ideals exactly correspond to line bundles thus we see that $$Pic(Spec \mathcal{O}_K)=Cl(\mathcal{O}_K)$$. For myself see my 203B HW5 Question6 for explanation.

We now have a number of facts about the class group

>Theorem: Every class contains an integral ideal $$\mathfrak{a}\subset \mathcal{O}_K$$ with $$ Nm(\mathfrak{a})\leq \sqrt{\vert D \vert}\frac{4}{\pi}^{r_2}\frac{n!}{n^n}$$ where $$n$$ is the degree of $$K$$, $$r_2$$ is the number of complex embeddings and $$D$$ is the discriminant which we will define later.

This implies the following result

>Theorem: $$Cl(\mathcal{O}_K)$$ is finite.

This follows by proving that the set of integral ideals with fixed norm $$n$$ is finite. This is easily seen since the norm is multiplicative, and the norm of some $$\mathfrak{p}$$ over $$p$$ is some $$p^f$$. Thus since ever $$p$$ has only finitely many $$\mathfrak{p}$$ above it. The theres only finitely many combinations such that the norm is less than any fixed $$n$$.

The next piece of our story is understanding how primes split in larger extensions. Consider an extension $$L/K$$ with associated number rings $$\mathcal{O}_L$$ over $$\mathcal{O}_K$$ with $$\mathfrak{p}\subset \mathcal{O}_K$$. Then one can see that there are only finitely many primes of $$\mathcal{O}_L$$ which lie over $$\mathfrak{p}$$ and also that the intersection of any $$\mathfrak{q}\subset \mathcal{O}_L$$ with $$\mathcal{O}_K$$ always results in a prime. Geometrically this corresponds to the fact we have a finite, flat, surjective map. Our goal is to understand how a prime can split.

To give names to numbers we know that generally the splitting will look like 

$$\mathfrak{p}\mathcal{O}_L=\mathfrak{q}_1^{e_1}\cdots \mathfrak{q}_r^{e_r}$$

We refer to each $$e_i$$ as the ramification index of $$\mathfrak{q}_i$$ over $$\mathfrak{p}$$ and set $$f_i=[\mathcal{O}_L/\mathfrak{q}_i \colon \mathcal{O}_K/\mathfrak{p}]$$ which we call the intertia index.

>Theorem: Given an extension $$L/K$$ of degree $$n$$ with $$\mathfrak{p}\mathcal{O}_L=\mathfrak{q}_1^{e_1}\cdots \mathfrak{q}_r^{e_r}$$, we have $$\sum_{i=1}^{r}e_if_i=n$$ generally and if $$L/K$$ is galois then all $$e_i=e_j$$ and $$f_i=f_j$$ for all primes $$\mathfrak{q}_i$$ and $$\mathfrak{q}_j$$ over the same prime.

>Definition: For an exntesion $$L/K$$ of number fields, the discriminant of a K-basis $$\alpha_1 \cdots \alpha_n $$ is the determinant squared of $$\sigma_j(\alpha_i)$$ where $$\sigma_j$$ are the $$n$$ embeddings of $$L$$ which are the same on $$K$$. One can envision these embeddings as indexed by the degree of the field extension corresponding to different roots of the minimal polynomial.

>Definition: This discriminant ideal for an extension $$\delta_{L/K}$$ is the ideal generated by the discriminats of all integral K-bases for $$L$$. Since the discrminant lands in $$K\cap \mathcal{O}_L=\mathcal{O}_K$$, we can regard this as an ideal of $$\mathcal{O}_K$$

>Theorem 1: A prime $$\mathfrak{p}$$ ramifies in $$L$$ if and only if $$\mathfrak{p}|\delta_{L/K}$$.

If you would like to see a proof of this fact I wrote a couple posts about it. 




------
