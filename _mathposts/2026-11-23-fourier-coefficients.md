---
title: 'Fourier Coefficients of Modular Forms'
date: 2026-11-23
author_profile: false
permalink: /posts/2026/11/fourier-coefficients/
tags:
  - Number Theory
  - Automoprhic Representations
---

When you first learn about modular forms, one often immediately decomposes them with a fourier expansion. 

>Definition: A modular form of weight $$k$$ level $$\Gamma=SL_2(\mathbb{Z})$$ is a function $$\mathbb{H}\to \mathbb{C}$$ which is \
>1: $$\forall \gamma=\begin{bmatrix}a&b\\ c&d\end{bmatrix} \in \Gamma$$, $$f(\gamma z)=j(\gamma,z)^{k}f(z)$$ where $$j(\gamma,z)=cz+d$$\(Modularity with respect to Gamma)\
>2: Holomorphic on $$\mathbb{H}$$\
>3 For $$q=e^{2\pi i z} $$ we have a fourier expansion as $$f(z)=\sum_{n\in \mathbb{Z}} a_n q^n$$ and that $$a_n=0$$ if $$n<0$$(Holomorphic at infinity)

This definition is only for modular forms with respect to the full sugroup $$\Gamma=SL_2(\mathbb{Z})$$. Before we discuss the correct definition for congruence subgroups, we should remark about how we achieve our fourier expansion. We have $$\begin{bmatrix}1&1\\0&1 \end{bmatrix} \in SL_2(\mathbb{Z})$$ which acts via $$z\to z+1$$ thus $$f(z)=f(z+1)$$ so modular forms of level $$SL_2(\mathbb{Z})$$ are periodic with period 1, so by general fourier analysis have an expansion as $$f(z)=\sum_{n\in \mathbb{Z}} a_n e^{2\pi i n z}$$ where $$a_n=e^{2\pi n y}\int_0^1f(x+iy)e^{-2\pi i nx}dx$$. 

We should really think of $$e^{2\pi i z}$$ as a character coming out of the fourier expansion rather than first thinking of it as a coordinate $$q$$.

In order to define modular forms with respect to congruence subgroups, it is fruitful to define an action of $$GL_2(\mathbb{Q})^+$$ on the space of holomorphic functions on $$\mathbb{H}$$.

> Proposition: If $$f$$ is a modular form of weight $$k$$, level $$\Gamma$$ and $$\rho \in GL_2(\mathbb{Q})^+$$, then $$f\vert_{\rho}(z)=det(\rho)^{k/2}j(\rho,z)^{-k}f(\rho z)$$ is a modular with respect to $$\rho^{-1}\Gamma\rho$$.


> Proposition: With the setup above, if $$\Gamma$$ is a congruence subgroup then $$\rho^{-1}\Gamma\rho$$ is also a congruence subgroup


Looking forward, we want our modular forms to be function on $$\Gamma \backslash \mathbb{P}^1(\mathbb{C})$$ and our boundary will end up being $$\Gamma \backslash \mathbb{P}^1(\mathbb{Q})$$ which will be finite. A representative of each orbit $$\alpha_i$$ is called a cusp. Since  $$SL_2({\mathbb{Z}})$$ acts transitively we can find some $$\rho$$ such that $$\rho \alpha_i=[0,1]=\infty$$.  
Since $$f\vert_{\rho^{-1}}(z)$$  is modular with respect to $$\rho\Gamma\rho^{-1}$$, then we know $$\begin{bmatrix}1&M \\ 0&1 \end{bmatrix}\in \rho\Gamma\rho^{-1}$$ for some $$M$$, thus our function is periodic and we have a fourier expansion 

$$\begin{aligned}
f(z)=\sum_{n\in \mathbb{Z}} a_n e^{2\pi i nz/M}
\end{aligned}
$$ 

We define a modular for to be holomorphic at a cusp if the fourier coefficients in this expansion vanish for $$n<0$$ for all cusps.

>Remark: The same definitions work for $$\Gamma$$ a subgroup of $$SL_2(\mathbb{R})$$ which has finite volume and with cusps being representatives of $$\Gamma \backslash \mathbb{P}^1(\mathbb{R})$$. The action described on the space of holomorphic functions by $$GL_2(\mathbb{Q})^+$$ extends to $$GL_2(\mathbb{R})^+$$. We mean that a modular form $$f$$ with respect to a general congruence subgroup $$\Gamma\subset SL_2(\mathbb{R})$$ with finite volume is one with satisfies modularity with respect to our subgroup, is holomorphic on $$\mathbb{H}$$ and is holomorphic at the cusps of $$\Gamma \backslash \mathbb{P}^1(\mathbb{R})$$ by translating each to $$\infty=[0,1]$$ with some $$\rho \in GL_2(\mathbb{R})^+$$ then expanding $$f\vert_{\rho^{-1}}(z)$$ which will be a congruence subgroup with respect to $$\rho\Gamma\rho^{-1}$$ which will still be a finite volume subgroup and will contain some $$\begin{bmatrix}1&t\\ 0&1 \end{bmatrix}$$ for a real $$t$$ and then we can expand as before and consider the condition on the fourier coefficients.

It is clear in both these scenarios that if we start with a modular form with respect to $$\Gamma$$ then our action preserves modularity, holomorphy on $$\mathbb{H}$$ and holormophy at $$\infty$$ since if we could already translate cusps to be holomoprhic then we can just translate the cusps of the new function to those same places. Thus we have an action of $$GL_2(\mathbb{Q})^+$$ (or more generally $$GL_2(\mathbb{R})^+$$) on the space of modular forms of fixed weight which changes the congruence subgroup. In the sequel to this post we can continue this story to define Hecke Operators but for now we will be content knowing how to define modular forms with respect to general congruence subgroups.

>New Definition: A modular form with respect to a congruence subgroup $$\Gamma(M)$$ and level $$k$$ is a function $$f: \mathbb{H}\to \mathbb{C}$$ which is \
>1: Modular with respect to $$\Gamma(M)$$\
>2: Holomorphic on $$\mathbb{H}$$\
>3: Holomorphic at the cusps. 

These functions have fourier expansions at $$\infty$$ as $$f(z)=\sum_{n\geq 0} a_n e^{2\pi i nz/M}$$ and we can live our lives happily with these functions until someone comes along and tells you to think about fourier coefficients of automoprhic forms. 

First we need to talk about automorphic forms. The asstute among you may have perked up seeing the function $$f\vert_{\rho}(z)=det(\rho)^{k/2}j(\rho,z)^{-k}f(\rho z)$$. We note that if f is modular with respect to $$\Gamma\subset SL_2(\mathbb{R})$$ then for all $$\gamma \in \Gamma$$, $$f\vert_{\gamma}(z)=f(z)$$. So our modular form is invariant under the action by our congruence subgroup. This motivates us to define a new function, taking group elements as input for some fixed z, as this function will be constant on $$\Gamma$$ then. We define for $$g\in SL_2(\mathbb{R})$$ $$\varphi(g)=j(g,i)^{-k}f(g i)$$.

We note that this function is constant on $$\Gamma$$ as we promised and ranging $$g$$ over $$g=\begin{bmatrix}1&x\\0&1 \end{bmatrix} \begin{bmatrix}y^{1/2}&0\\0&y^{-1/2} \end{bmatrix}$$ gives us $$\varphi(g)=y^{k/2}f(z)$$. To fully understand our function we need to evaluate it on $$k_{\theta}=\begin{bmatrix} cos(\theta)&-sin(\theta)\\ sin(\theta)&cos(\theta) \end{bmatrix}$$ which fixes $$i$$ thus $$\varphi(k_{\theta})=(i sin{\theta}+cos(\theta))^{-k/2}f(i)=e^{\pi i \theta k/2 }f(i)=e^{\pi i \theta k/2}\varphi(1)$$. This determines the function everywhere since $$SL_2(\mathbb{R})=SO_2(\mathbb{R}) \begin{bmatrix}1&n\\0&1 \end{bmatrix} \begin{bmatrix}a&0\\0&a^{-1} \end{bmatrix}$$. 

Now we need to extend our function to $$SL_2(\mathbb{A})$$. By strong approximation we have that $$SL_2(\mathbb{A})=SL_2(\mathbb{Q})SL_2(\mathbb{R})K$$ where $$K$$ is the closure of $$\Gamma \in SL_2(\hat{\mathbb{Z}})$$ meaning that $$SL_2(\mathbb{Q})\cap K=\Gamma$$. For an arbitrary adele $$g$$ we can split it into $$\gamma gk$$ where $$g$$ is any component at the infinite place and $$k$$ is a component at all of the finite places living in $$K$$. Our function is well defined as if we have two representatives $$\gamma_1g_1k_1=\gamma_2g_2k_2$$ then $$\gamma_2^{-1}\gamma_1=g_2k_2k_1^{-1}g_1^{-1}$$ so at the finite places $$\gamma_2^{-1}\gamma_1=k_2k_1^{-1}$$ thus is in $$\Gamma$$ and thus $$g_2g_1^{-1}\in \Gamma$$ since $$\gamma_2\gamma_1^{-1}$$ is embedded diagonally. Thus we get invariance.

We have lifted $$f$$ to a function on $$SL_2(\mathbb{A})$$ which is invariant by $$SL_2(\mathbb{Q})$$, invariant by $$K$$, a compact open of the finite adeles and transforms by a one dimensional family under $$K_{\infty}=SO_2(\mathbb{R})$$. For the time being we shall skip the checks of $$Z_G$$ finiteness and moderate growth and accept that what we have in our hands is an automrophic form. (I have sat down and done the check of moderate growth as they are related to fourier coefficients).

Now we can introduce the analogue of fourier coefficients for $$G=GL_n$$.

>Definition: Fix $$B_n$$ the set of upper triangular matrices and $$N_n$$ its unipotent subgroup. We also fix a character $$\psi: \mathbb{A}_F \to \mathbb{C}^{\times}$$ which is trivial on $$N_n(F)$$. Then for any smooth vector $$\varphi \in L^2_{cusp}([G])$$ we have $$\varphi(g)=\sum_{\gamma\in N_{n-1}(F)\backslash GL_{n-1}(F)} W^{\varphi}_{\psi}(\begin{bmatrix}\gamma & \\ &1 \end{bmatrix}g)$$ where $$W^{\varphi}_{\psi}(g)=\int_{[N_n]}\varphi(ng)\bar{\psi}(n)dn$$.

One can look at Getz and Hahn's book to see a proof of the $$GL_2$$ case, which we shall follow for $$SL_2$$ to come to a convenient formulation.

For $$SL_2$$ we see that our unipotent of matrices of the form $$\begin{bmatrix}1&x\\0&1 \end{bmatrix}$$ gives us a copy of $$F\backslash \mathbb{A}_F$$ thus we can preform classic fourier analysis for the function $$x \to \varphi(\begin{bmatrix}1&x\\0&1 \end{bmatrix}g)$$ to get that $$\varphi(g)=\sum_{a\in F^{\times}}W^{\varphi}_{\psi_a}(g)$$ where $$\psi_a(x)=\psi(ax)$$ for our fixed $$\psi$$. 

One can further manipulate this formulation to prove the result above or a slightly different result for $$SL_2$$. It is not clear to me from my own research whether a general expansion decomposition is written down for $$SL_n$$ but we shall only concern ourselves with $$SL_2$$.

Lets check for $$SL_2$$ that the Whitaker expansion collapses back to our classical fourier expansion when we take $$\psi(x)=e^{2\pi i x}$$ at the infinite place, $$e^{-2\pi i \{x\}_p }$$ at the finite places and set $$g_{\infty}=\begin{bmatrix}1&x\\0&1 \end{bmatrix} \begin{bmatrix}y^{1/2}&0\\0&y^{-1/2} \end{bmatrix} $$

By direct computation we see that $$W_{\psi_a}^{\varphi}(g_{\infty})=\int_{[N]}\varphi(ng)\bar{\psi}(an)dn=\int_{\mathbb{Q}\backslash \mathbb{A}}y^{k/2}f(\begin{bmatrix}1&x\\0&1 \end{bmatrix} z)e^{-2\pi i ax}dx$$. We know that $$\mathbb{Q}\backslash \mathbb{A}=[0,N)\times N\hat{\mathbb{Z}}$$ so our integral splits over these terms. The component of this integral at infinity will be $$y^{k/2}\int_0^Nf(x+z)e^{-2\pi i ax}dx$$ which up to a change of variables will be a classical fourier coefficent. Thus by the same bounding arguement one can preform in the classical setting from the moderate growth condition, we conclude that our integral vanishes when $$a<0$$.

The finite component of the integrals will be $$\prod \int_{N\hat{\mathbb{Z}}_p}\psi_p(ax_p)dx_p$$ and this will clearly vanish unless $$aN\hat{\mathbb{Z}}_p\subset \mathbb{Z}_p$$. This is because our character function is trivial exactly on $$\mathbb{Z}_p$$.  thus $$Na\in \mathbb{Z}_p\cap \mathbb{Q}=\mathbb{Z}$$ thus $$a\in \mathbb{Z}/N$$ in order for our integral to be nonzero. Thus our fourier coefficients have bounded denominators.

So we see that the fourier coefficients as we expand over $$a\in \mathbb{Q}$$ vanish unless $$a>0$$ and $$a$$ has denominator bounded by a fixed $$N$$, and if one works a little harder you can directly compute these adelic fourier coefficients since all thats missing is the final computation of the local integrals at the finite places.

------
