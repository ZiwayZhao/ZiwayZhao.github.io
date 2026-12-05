---
layout: "research"
title: "Deriving Relative Updates from Scale Invariance"
date: "2026-12-05 12:00:00 +0800"
description: "From parameter-scale covariance and loss-scale invariance to a relative update rule and its effective learning rate."
lang: "en"
permalink: "/blog/2026/invariance-to-relative-updates-en/"
tags: ["optimization", "elr"]
categories: ["research-notes"]
related_posts: false
giscus_comments: false
disqus_comments: false
toc: true
series: "relative-updates-en"
series_order: 1
reading_minutes: 10
---

[中文版 / Read in Chinese]({{ '/blog/2026/invariance-to-relative-updates/' | relative_url }})

<!-- article-source:start -->
The same function can have two parameterizations. One stores a parameter $$w$$ directly; the other stores $$\hat w=cw$$ and divides by $$c$$ in the forward pass. At corresponding parameter values, the two parameterizations compute the same function:

$$
\hat\ell(\hat w)=\ell\!\left(\underbrace{\hat w/c}_{\text{convert back to }w}\right).
$$

Think of measuring the same length in meters or centimeters. If $$\ell(w)=w^2$$ and $$c=10$$, then $$\hat\ell(\hat w)=\hat w^2/100$$. Comparing $$\ell(3)=9$$ with $$\hat\ell(3)=0.09$$ compares different underlying parameters. The point corresponding to $$w=3$$ is $$\hat w=30$$, and $$\ell(3)=\hat\ell(30)=9$$. More generally, $$\hat\ell(cw)=\ell(w)$$. If the model's forward computation is reparameterized in the same way, its predictions also agree for every input $$x$$.

## Reparameterization changes an SGD update

Apply SGD with the same learning rate $$\eta$$ to both parameterizations. When we train $$\ell(w)$$, the step in $$w$$ is $$\eta$$ times the gradient. When we train $$\hat\ell(\hat w)=\ell(\hat w/c)$$ and convert the result back to $$w$$, the step is smaller by a factor of $$c^2$$. For $$c=10$$, it is only one hundredth as large, even though the model function is unchanged.

The two factors of $$c$$ come from different places:

1. By the chain rule, $$\nabla_{\hat w}\hat\ell(\hat w)=g/c$$. The gradient in the stored coordinates is $$c$$ times smaller.
2. A step measured in $$\hat w$$ must be divided by $$c$$ when converted back to $$w$$.

Thus, if $$\hat w_t=cw_t$$,

$$
\hat w_{t+1}=\hat w_t-\eta\,g_t/c
\quad\Rightarrow\quad
w_{t+1}=w_t-c^{-2}\eta g_t.
$$

With the same numerical learning rate, the effective SGD step in the original coordinates is multiplied by $$c^{-2}$$. We would have to compensate for the reparameterization to recover the same trajectory.

## Different blocks need different compensation

Consider two parameter blocks with $$c_A=10$$ and $$c_B=2$$. Let $$\ell(A,B)=A^2+B^2$$ at $$A=3$$ and $$B=4$$. Store $$\hat A=10A=30$$ and $$\hat B=2B=8$$, dividing by the respective factors in the forward pass:

$$
\hat\ell(\hat A,\hat B)=(\hat A/10)^2+(\hat B/2)^2.
$$

At these corresponding points,

$$
\nabla\ell(A,B)=(2A,2B)=(6,8),\qquad
\nabla\hat\ell(\hat A,\hat B)=(2\hat A/100,2\hat B/4)=(0.6,4).
$$

|  | **$$\ell$$: A** | **$$\hat\ell$$: $$\hat A$$** | **$$\ell$$: B** | **$$\hat\ell$$: $$\hat B$$** |
| --- | --- | --- | --- | --- |
| Stored parameter | 3 | 30 | 4 | 8 |
| Gradient | 6 | 0.6 | 8 | 4 |
| After one SGD step, converted to original coordinates | 2.4 | 2.994 | 3.2 | 3.8 |
| Learning-rate multiplier needed to match $$\ell$$ | — | 100 | — | 4 |

For example, with $$\eta=0.1$$, matching the first trajectory requires multiplying the learning rate for $$\hat A$$ by $$c_A^2=100$$ and that for $$\hat B$$ by $$c_B^2=4$$:

$$
\hat A\leftarrow30-(100\eta)\cdot0.6=24,\qquad A=24/10=2.4,
$$

$$
\hat B\leftarrow8-(4\eta)\cdot4=6.4,\qquad B=6.4/2=3.2.
$$

Could an update rule perform this compensation itself? We want to use one learning-rate coefficient for both blocks, without passing their scaling factors to the optimizer. Starting from $$\hat A_0=c_AA_0$$ and $$\hat B_0=c_BB_0$$, we want $$\hat A_t=c_AA_t$$ and $$\hat B_t=c_BB_t$$ at every step.

## Parameter-scale covariance

Write a general update as $$w\leftarrow w-\phi$$, where $$\phi$$ is the actual update vector. Without weight decay, a conventional optimizer often has $$\phi=\eta u$$: $$u=g$$ for SGD, while Adam constructs $$u$$ from gradient history.

Suppose $$\hat w_t=cw_t$$. The next parameters remain corresponding exactly when

$$
w_{t+1}=w_t-\phi,\qquad \hat w_{t+1}=\hat w_t-\hat\phi,
$$

$$
\hat w_t-\hat\phi=c(w_t-\phi)=\hat w_t-c\phi
\quad\Longleftrightarrow\quad
\boxed{\hat\phi=c\phi.}
$$

If this relation holds at every step, corresponding initial parameters stay corresponding along the whole trajectory.

Treat the update as a function $$\phi(w,g)$$, where $$g=\nabla\ell(w)$$. For $$\hat\ell(\hat w)=\ell(\hat w/c)$$, set $$z_j=\hat w_j/c$$. The chain rule gives

$$
\frac{\partial\hat\ell}{\partial\hat w_i}
=\sum_{j=1}^n
\frac{\partial\ell}{\partial z_j}
\frac{\partial z_j}{\partial\hat w_i}.
$$

Since $$z_j$$ depends only on $$\hat w_j$$,

$$
\frac{\partial z_j}{\partial\hat w_i}
=\begin{cases}1/c,&j=i,\\0,&j\ne i,\end{cases}
\qquad
\frac{\partial\hat\ell}{\partial\hat w_i}
=\frac1c\frac{\partial\ell}{\partial z_i}.
$$

Therefore $$\nabla_{\hat w}\hat\ell(\hat w)=g/c$$. The reparameterized optimizer receives $$(cw,g/c)$$ and must output $$c\phi(w,g)$$:

$$
\boxed{\phi(cw,g/c)=c\phi(w,g).}
$$

I call this requirement **parameter-scale covariance**. It concerns a change of parameter coordinates *together with* the corresponding change in the forward computation.

### A power-law family aligned with the gradient

SGD gives $$\phi(w,g)=\eta g$$. Under $$(w,g)\mapsto(cw,g/c)$$, this becomes $$\eta g/c$$, whereas covariance requires $$c\eta g$$. Keep the gradient's direction but supply the missing scale through a scalar $$s(w,g)$$:

$$
\phi(w,g)=\eta\,s(w,g)\,g,\qquad
s(cw,g/c)=c^2s(w,g).
$$

As a construction, let $$s$$ depend only on the lengths of $$w$$ and $$g$$, and try a power law:

$$
s(w,g)=\lVert w\rVert^a\lVert g\rVert^b,\qquad
\phi(w,g)=\eta\lVert w\rVert^a\lVert g\rVert^b g.
$$

For nonzero $$w,g$$,

$$
\phi(cw,g/c)
=c^{a-b-1}\phi(w,g).
$$

Covariance requires $$a-b-1=1$$, or $$a-b=2$$. Setting $$b=p-1$$ and $$a=p+1$$ yields

$$
\boxed{\phi_p(w,g)=\eta\lVert w\rVert^{p+1}\lVert g\rVert^{p-1}g,\qquad p\in\mathbb R.}
$$

Every $$p$$ in this deliberately chosen family satisfies parameter-scale covariance. This is a construction within the assumptions of gradient alignment and power-law scaling, not a classification of all possible optimizers.

## Invariance to a global scaling of the loss

Parameter-scale covariance leaves $$p$$ undetermined. Consider another change: multiply the entire loss by a positive constant $$k$$, writing $$\bar\ell(w)=k\ell(w)$$. Parameters, predictions, and data stay the same; the gradient becomes $$kg$$.

For example, summing the losses of $$N$$ samples instead of averaging them changes the loss and its gradient by a factor of $$N$$:

$$
\ell_{\mathrm{mean}}(w)=\frac1N\sum_{j=1}^N\ell_j(w),\qquad
\ell_{\mathrm{sum}}(w)=\sum_{j=1}^N\ell_j(w)=N\ell_{\mathrm{mean}}(w).
$$

The minimizers agree, but SGD with the same learning rate takes an $$N$$-times larger step on the summed loss. We want the update rule to avoid a learning-rate adjustment made solely because the whole loss changed units. This motivates **loss-scale invariance**:

$$
\boxed{\phi(w,kg)=\phi(w,g),\qquad k>0.}
$$

The two requirements address different transformations:

$$
\begin{aligned}
\ell\to\hat\ell:&\qquad (w,g)\mapsto(cw,g/c),\\
\ell\to\bar\ell=k\ell:&\qquad (w,g)\mapsto(w,kg).
\end{aligned}
$$

Parameter-scale covariance alone does not imply loss-scale invariance.

### Selecting a relative update

Apply loss scaling to the power-law family:

$$
\phi_p(w,kg)=\eta\lVert w\rVert^{p+1}\lVert kg\rVert^{p-1}(kg)
=k^p\phi_p(w,g).
$$

For a nonzero update to remain unchanged under every $$k>0$$, this family requires $$p=0$$. Consequently,

$$
\boxed{p=0,\qquad
\phi_0(w,g)=\eta\lVert w\rVert\frac{g}{\lVert g\rVert}.}
$$

The uniqueness claim applies **within this power-law family**. Scaling the *entire* loss also differs from changing the relative weight of two objectives, such as changing $$\lambda$$ in $$\ell_1+\lambda\ell_2$$.

Together, the two requirements say the update is positively homogeneous of degree one in the weights and degree zero in the gradient:

$$
\phi(cw,g)=c\phi(w,g),\qquad
\phi(w,kg)=\phi(w,g).
$$

## Let an optimizer choose the direction

The SGD-based construction gives

$$
\phi_0(w,g)=\eta\lVert w\rVert\frac{g}{\lVert g\rVert}.
$$

The unit gradient chooses the direction; $$\eta\lVert w\rVert$$ chooses the length. We can use another optimizer to choose a direction $$u$$ and retain the same relative length:

$$
\boxed{\phi=
\underbrace{\eta\lVert w\rVert}_{\text{update length}}
\underbrace{\frac{u}{\lVert u\rVert}}_{\text{unit direction}}.}
$$

This extension requires care. Under reparameterization, the unit directions output by the optimizer must match:

$$
\frac{\hat u}{\lVert\hat u\rVert}=\frac{u}{\lVert u\rVert}.
$$

Then $$\eta\lVert cw\rVert\,\hat u/\lVert\hat u\rVert=c\phi$$. If the optimizer carries history, its state transformation must also be considered. Likewise, under global loss scaling, the direction of $$u_k$$ must equal that of $$u$$ for the updates to match. For SGD, $$u_k=kg$$ with $$k>0$$, and normalization removes this factor. Normalizing $$u$$ does not, by itself, prove invariance for every stateful optimizer.

## What does $$\eta$$ control? Effective learning rate

Compare ordinary SGD with the relative update:

$$
\begin{aligned}
\text{SGD:}\qquad &\Delta w=-\eta g,\\
\text{relative update:}\qquad
&\Delta w=-\eta\lVert w\rVert\frac{g}{\lVert g\rVert}.
\end{aligned}
$$

When corresponding trajectories satisfy $$\hat w=cw$$ and $$\Delta\hat w=c\Delta w$$, the absolute update lengths differ, but the ratio of update length to current weight length agrees:

$$
\frac{\lVert\Delta\hat w\rVert}{\lVert\hat w\rVert}
=\frac{c\lVert\Delta w\rVert}{c\lVert w\rVert}
=\frac{\lVert\Delta w\rVert}{\lVert w\rVert}.
$$

Call this ratio the **effective learning rate** (ELR):

$$
\boxed{\eta_{\mathrm{eff}}:=
\frac{\underbrace{\lVert\Delta w\rVert}_{\text{update length}}}
{\underbrace{\lVert w\rVert}_{\text{current weight length}}}.}
$$

For ordinary SGD, $$\eta_{\mathrm{eff}}=\eta\lVert g\rVert/\lVert w\rVert$$, so the numerical learning rate alone does not set the relative step. For the constructed relative update,

$$
\lVert\Delta w\rVert
=\left\lVert-\eta\lVert w\rVert\frac{g}{\lVert g\rVert}\right\rVert
=\eta\lVert w\rVert,
\qquad
\boxed{\eta_{\mathrm{eff}}=\eta.}
$$

Here $$\eta=0.01$$ means the update vector is exactly 1% as long as the current weight vector, provided the vectors being normalized are nonzero. We can write the same rule with $$\eta_{\mathrm{eff}}$$ to make its meaning explicit:

$$
\boxed{\Delta w=
-\underbrace{\eta_{\mathrm{eff}}\lVert w\rVert}_{\text{actual step length}}
\underbrace{\frac{u}{\lVert u\rVert}}_{\text{unit direction}}.}
$$

ELR thus describes and directly controls the relative step length; it is more informative here than a coefficient multiplying a raw gradient or optimizer output.

## Returning to the two blocks

Apply the gradient-based relative update independently to $$A$$ and $$B$$ with the same $$\eta=0.1$$. All four gradients in our example are positive, so each parameter decreases:

|  | **$$\ell$$: A** | **$$\hat\ell$$: $$\hat A$$** | **$$\ell$$: B** | **$$\hat\ell$$: $$\hat B$$** |
| --- | --- | --- | --- | --- |
| Current parameter | 3 | 30 | 4 | 8 |
| Update length, $$\eta$$ times parameter length | 0.3 | 3 | 0.4 | 0.8 |
| Parameter after the update | 2.7 | 27 | 3.6 | 7.2 |
| Converted to original coordinates | 2.7 | 27/10 = 2.7 | 3.6 | 7.2/2 = 3.6 |

The update automatically scales tenfold for $$\hat A$$ and twofold for $$\hat B$$. No block-specific learning-rate compensation is needed. Since $$\Delta\hat A=c_A\Delta A$$ and $$\Delta\hat B=c_B\Delta B$$ at every corresponding point, corresponding initial parameters give corresponding full trajectories.

## From scale compensation to relative step control

Starting with the question of whether training should depend on how the same model is parameterized, we formulated parameter-scale covariance and then loss-scale invariance. Within a specified power-law family aligned with the gradient, the two requirements selected a relative update. ELR gives its learning-rate coefficient a direct geometric meaning: the fraction of the current weight length traveled at each step.

The next question is what this relative update implies for learning when *the model's own loss* is scale invariant. How much does it rotate the weight direction, and what—if anything—does a fixed-norm constraint add? I take up those questions in [Part II]({{ '/blog/2026/relative-updates-and-hypersphere-en/' | relative_url }}).

The covariance perspective and two scaling requirements were inspired by Su Jianlin's [“From Parameter Symmetry to Effective Learning Rate”](https://kexue.fm/archives/11985).
<!-- article-source:end -->
