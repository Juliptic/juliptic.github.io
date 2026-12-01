---
title: 'Adelic Integration'
date: 2026-11-30
author_profile: false
permalink: /posts/2026/11/adelic-integration/
tags:
  - Number Theory
  - Automoprhic Representations
---

We discuss the precise conditions for adelic integration

First, we start with p-adic integration at a single place. We can place a measure $$\mu$$ on $$\mathbb{Q}_p$$ such that $$\mathbb{Z}_p$$ has volume 1 and $$\mu(p^n\mathbb{Z}_p)=p^-n$$. Now consider $$f\in C^{\infty}_{c}(\mathbb{Q}_p)$$. Since $$f$$ has compact support we can take it to be $$K$$ and since it is locally constant we can find a finite collection of $$U_i$$ which cover $$K$$ on which the function is locally constant. As a picture this would likely mean our function is nonzero on some open balls $$x+p^k\mathbb{Z}_p$$. Thus for representatives $$x_i\in U_i$$ we have $$f=\sum f(x_i)1_{U_i}$$ and thus its integral is $$\int_{\mathbb{Q}_p}f(x)dx= \sum f(x_i)\mu(U_i)$$.

This is a nice class of functions, it takes care of most objects of interest, but one can also integrate some other types of functions. Consider a function which is the indicator function on $$\mathbb{Z}_p$$ and which on larger elements outputs $$\vert q\vert^{-s}$$ for some real number $$s$$. Then on $$p^{-n}\mathbb{Z}_p \backslash p^{-n+1}\mathbb{Z}_p$$ which has volume $$p^n-p^{n-1}=p^n(1-1/p)$$ our function outputs $$p^{ns}$$, so our integral becomes $$1+\sum_{n=1}^{\infty}p^{ns}p^{n}(1-1/p)=1+(1-1/p)\sum_{n=1}^{\infty}p^{n(s+1)}$$ which converges for good $$s$$. 

Now we extend these ideas to $$\mathbb{A}_{\mathbb{Q}}$$. We consider functions in $$S(\mathbb{A}_{\mathbb{Q}})$$ which are locally constant and compactly supported at the finite places and which are schwartz at infinity. Now our same argument from above goes through at the finite places where we are supported on some compact open and which we can take a finite cover of it such that our function is constant on each open. These open sets look like $$\prod_{p\not \in S}\mathbb{Z}_p\times \prod_{p\in S}x_i+p^{k_i}\mathbb{Z}_p$$. Then our function is just a sum of indicator functions on these large compact opens times the value of the function at one of the points. This makes it pretty easy to integrate our functions over any restricted product as nothing will happen at the primes where our function is just the indicator on $$\mathbb{Z}_p$$ and at the finite places where it isn't we just preform classical integration. 


Now we must extend these ideas to reductive groups $$G$$ and their adelic points $$G(\mathbb{A})$$. Again since life is nice our argument above should go through for functions in $$S(G(\mathbb{A}))$$ as they will split into sums of functions which are indicators on large open compacts covering our compact set which is contained in $$G{\mathbb{Z}_p}$$ on which we are supported. 

Of course as we saw before sometimes you can integrate weird functions and still converge. But in general for a function which is locally constant on a space with countably many disjoint opens $$U_i$$ then our integral is $$\int f(x)dx=\sum f(x_i)\mu(U_i)$$ and then the question of whether this converges comes down to the values of the functions. For example compact support kills half of these terms and locally constant usually reduces this to a finite sum, but even without that we can still converge if our terms decay fast enough.

Now we should talk about the other big class of functions we care about, automorphic forms. We first note that automorphic forms are not compactly supported but are locally constant over $$G(\mathbb{A})$$. This means that our integrals over all of $$G(\mathbb{A})$$ will basically never converge but we can hope they will on quotients.




------
