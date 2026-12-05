---
layout: "research"
title: "After Relative Updates: What Does a Hypersphere Constraint Add?"
date: "2026-12-05 12:01:00 +0800"
description: "A geometric and trajectory-level analysis that separates relative step control from a fixed-norm constraint."
lang: "en"
permalink: "/blog/2026/relative-updates-and-hypersphere-en/"
tags: ["optimization", "elr", "hyperball"]
categories: ["research-notes"]
related_posts: false
giscus_comments: false
disqus_comments: false
toc: true
series: "relative-updates-en"
series_order: 2
reading_minutes: 20
---

[中文版 / Read in Chinese]({{ '/blog/2026/relative-updates-and-hypersphere/' | relative_url }})

<!-- article-source:start -->
In [Part I]({{ '/blog/2026/invariance-to-relative-updates-en/' | relative_url }}), storing parameter block $$A$$ at ten times its original scale and block $$B$$ at twice its scale required separate learning-rate compensation under ordinary SGD. We instead asked an update rule to handle such changes. Parameter-scale covariance and loss-scale invariance led, within a specified construction, to the **relative update**

$$
\Delta w=
-\underbrace{\eta\lVert w\rVert}_{\text{update length}}
\underbrace{\frac{g}{\lVert g\rVert}}_{\text{unit gradient direction}}.
$$

The gradient is normalized, while the update length is set to $$\eta\lVert w\rVert$$. Thus $$\eta$$ directly controls the update length *relative to* the current weight length, rather than a fixed absolute distance. Applying the same rule to $$A$$ and $$B$$ preserves corresponding trajectories under their different parameter scales. Its coefficient equals the effective learning rate defined in Part I:

$$
\eta_{\mathrm{eff}}:=\frac{\lVert\Delta w\rVert}{\lVert w\rVert}=\eta.
$$

## First distinguish reparameterization from scale invariance

Recall the loss $$\ell(A,B)=A^2+B^2$$, with $$\ell(3,4)=25$$. If we store $$\hat A=10A$$ and $$\hat B=2B$$ *and divide by those factors in the forward pass*, the reparameterized expression is

$$
\hat\ell(\hat A,\hat B)=(\hat A/10)^2+(\hat B/2)^2.
$$

Consequently, $$\hat\ell(30,8)=25=\ell(3,4)$$. But keeping the original loss unchanged and directly substituting the enlarged parameters gives $$\ell(30,8)=30^2+8^2=964$$. The distinction is whether the forward computation has changed with the stored coordinates.

Part I studied the former relation, $$\hat\ell(cw)=\ell(w)$$ with $$\hat\ell(\hat w):=\ell(\hat w/c)$$. **Scale invariance of the model's objective** is a different statement:

$$
\underbrace{\ell(cw)=\ell(w)}_{\text{same loss, directly scaled parameter}},\qquad c>0.
$$

The first equality can be constructed by reparameterizing the forward pass. The second depends on the model architecture; the quadratic example does not satisfy it. This article asks what relative updates do when a parameter block *does* have the second property, and then what fixing its norm adds.

## How does a relative update change weight direction?

### Why direction matters for a scale-invariant objective

Hold other parameters fixed and update $$w$$ to $$w+\Delta w$$. If the objective is strictly scale invariant in this block, then moving along the same positive ray cannot lower the loss:

$$
w+\Delta w=cw
\quad\Longrightarrow\quad
\ell(w+\Delta w)=\ell(cw)=\ell(w).
$$

Thus, if an update lowers the loss, the unit direction of a nonzero weight must change:

$$
\ell(w+\Delta w)<\ell(w)
\quad\Longrightarrow\quad
\frac{w+\Delta w}{\lVert w+\Delta w\rVert}
\ne\frac{w}{\lVert w\rVert}.
$$

We must distinguish the direction of the *step* $$\Delta w$$ from the change in the weight's direction as seen from the origin. The angle $$\theta$$ below measures the latter.

![The update direction and the change in weight direction]({{ '/assets/img/blog/relative-updates/en/blog2-update-and-direction.png' | relative_url }})

### Equal relative step lengths can produce different rotations

Setting $$\eta$$ in the relative update fixes $$\lVert\Delta w\rVert/\lVert w\rVert$$. Does that also fix the amount by which the weight rotates? For fixed $$w$$ and update length, all possible endpoints $$w+\Delta w$$ lie on a circle centered at the tip of $$w$$. They have the same ELR but can point in different directions from the origin.

![Equal-length updates can yield different weight rotations]({{ '/assets/img/blog/relative-updates/en/blog2-equal-step-different-turn.png' | relative_url }})

One step can move inward along the original weight direction without crossing the origin, producing zero rotation. Another step of equal length can move transversely and produce a positive rotation. **ELR alone fixes a length ratio, not the angle.** The step's orientation relative to $$w$$ matters too.

To measure the directional change, normalize the old and new weights and take the distance between their unit vectors. This is the **angular update size** (AUS):

$$
\mathrm{AUS}:=
\left\lVert
\frac{w+\Delta w}{\lVert w+\Delta w\rVert}
-\frac{w}{\lVert w\rVert}
\right\rVert.
$$

If their angle is $$\theta$$, AUS is the corresponding chord length on the unit circle:

$$
\mathrm{AUS}=2\sin(\theta/2).
$$

### Why scale invariance makes the gradient perpendicular to the weight

The particular update from Part I is $$\Delta w=-\eta\lVert w\rVert g/\lVert g\rVert$$. It points opposite the current gradient $$g$$. To locate its endpoint relative to $$w$$, first determine the gradient's direction.

Assume the objective is differentiable and, with all other parameters fixed, satisfies $$\ell(cw)=\ell(w)$$ for every $$c>0$$. Along the positive ray through $$w$$, loss is constant, so its directional derivative there is zero.

![Scale invariance, radial flatness, and a perpendicular gradient]({{ '/assets/img/blog/relative-updates/en/blog2-scale-invariance-gradient.png' | relative_url }})

The directional derivative along $$w/\lVert w\rVert$$ is the projection of $$g$$ onto that unit direction. Therefore

$$
\left\langle g,\frac{w}{\lVert w\rVert}\right\rangle=0
\quad\Longrightarrow\quad
\langle w,g\rangle=0.
$$

The algebraic argument is equally direct. Hold $$w$$ fixed and differentiate the constant function $$\ell(cw)=\ell(w)$$ with respect to $$c$$:

$$
\frac{d}{dc}\ell(cw)=0.
$$

By the chain rule, the left-hand side is

$$
\frac{d}{dc}\ell(cw)
=\sum_i[\nabla\ell(cw)]_i\frac{d(cw_i)}{dc}
=\langle w,\nabla\ell(cw)\rangle.
$$

Setting $$c=1$$ gives $$\langle w,g\rangle=0$$. Thus the current gradient, and the negative-gradient relative update, are perpendicular to the weight under this scale-invariance assumption.

### Rotation and AUS for a perpendicular update

When $$\Delta w\perp w$$, the origin, the old endpoint, and the new endpoint form a right triangle. The right angle is at the old endpoint; $$w$$ is adjacent to the rotation angle at the origin and $$\Delta w$$ is opposite it.

![Perpendicular negative-gradient update and weight rotation]({{ '/assets/img/blog/relative-updates/en/blog2-perpendicular-update-triangle.png' | relative_url }})

Therefore

$$
\tan\theta
=\frac{\lVert\Delta w\rVert}{\lVert w\rVert}
=\eta_{\mathrm{eff}},
$$

and

$$
\boxed{
\theta=\arctan\eta_{\mathrm{eff}},\qquad
\mathrm{AUS}=2\sin\!\left(\frac{\arctan\eta_{\mathrm{eff}}}{2}\right).
}
$$

For small steps, $$\arctan\eta_{\mathrm{eff}}\approx\eta_{\mathrm{eff}}$$ and $$\mathrm{AUS}\approx\eta_{\mathrm{eff}}$$. In the strict scale-invariant, current-gradient setting, choosing $$\eta$$ in the relative update sets $$\eta_{\mathrm{eff}}=\eta$$ and $$\theta=\arctan\eta$$. **Controlling this rotation does not require fixing the weight norm.** Even if $$\lVert w\rVert$$ changes, the step length changes in the same proportion.

## Add a fixed-norm constraint after controlling the relative step

The relative update already gives $$\lVert\Delta w\rVert/\lVert w\rVert=\eta$$. It preserves the two scaling properties of Part I without requiring a constant $$\lVert w\rVert$$. Indeed, when $$\Delta w\perp w$$,

$$
\lVert w+\Delta w\rVert^2
=\lVert w\rVert^2+\lVert\Delta w\rVert^2
=\lVert w\rVert^2(1+\eta^2).
$$

The norm grows, while the next step's length can still be defined relative to that new norm. A fixed-norm constraint adds the requirement $$\lVert w\rVert=R>0$$. Such weights lie on a hypersphere centered at the origin. Why impose this extra constraint once relative step length is controlled?

### A representative on each positive ray

Under $$\ell(cw)=\ell(w)$$, the points $$w/2$$, $$w$$, and $$2w$$ have the same loss. Every positive ray intersects the sphere of radius $$R$$ once, at $$Rw/\lVert w\rVert$$.

![Selecting a fixed-length representative from each positive ray]({{ '/assets/img/blog/relative-updates/en/blog2-ray-representatives.png' | relative_url }})

Taking $$c=R/\lVert w\rVert$$ in scale invariance yields

$$
\ell\!\left(R\frac{w}{\lVert w\rVert}\right)=\ell(w).
$$

Restricting nonzero parameters to the sphere therefore does not discard an attainable *loss value*. But this pointwise observation is not yet a statement about training: a projected parameter enters the next gradient calculation. Will repeated projection preserve the full trajectory of directions and losses?

## Decomposing Hyperball into a relative update and projection

Hyperball starts with radius $$R=\lVert w_0\rVert$$. Each step first reaches a temporary point $$v$$, then projects it back to radius $$R$$. Write $$\mathrm N(x)=x/\lVert x\rVert$$:

$$
\begin{aligned}
v&=w-\underbrace{\eta R}_{\text{pre-projection step length}}
\underbrace{\mathrm N(u)}_{\text{unit direction}},\\[0.7em]
w^+&=\underbrace{R}_{\text{fixed norm}}
\underbrace{\mathrm N(v)}_{\text{direction of the temporary point}}.
\end{aligned}
$$

At the start of each step, $$\lVert w\rVert=R$$. The first line is a relative update to $$v$$; the second restores its norm. The normalization requires $$u\ne0$$ and $$v\ne0$$.

![Set a relative step to v, then restore radius R without changing direction]({{ '/assets/img/blog/relative-updates/en/blog2-relative-update-and-projection-two-steps-v2.png' | relative_url }})

The projection multiplies $$v$$ by the positive number $$R/\lVert v\rVert$$. It changes the temporary point's norm but preserves its unit direction:

$$
\lVert w^+\rVert=R,\qquad
\frac{w^+}{\lVert w^+\rVert}=\frac{v}{\lVert v\rVert}.
$$

However, the **actual final displacement** is $$w^+-w$$, not $$v-w$$. Since both endpoints lie on the radius-$$R$$ sphere,

$$
\underbrace{\frac{\lVert w^+-w\rVert}{R}}_{\text{actual post-projection ELR}}
=\left\lVert\frac{w^+}{R}-\frac{w}{R}\right\rVert
=\mathrm{AUS}.
$$

This generally differs from the pre-projection coefficient $$\eta$$. If the update is perpendicular to $$w$$, $$\tan\theta=\eta$$; the two lengths are close only for small steps. Without projection, Part I's $$\eta$$ equals the actual relative displacement exactly. With projection, it specifies the pre-projection step length relative to $$R$$.

Hyperball thus combines **pre-projection relative step control** and **restoration of a fixed norm**. Distinguishing their effects is essential. For comparison, an ordinary step $$\Delta w=-\eta u$$ has relative length $$\eta\lVert u\rVert/\lVert w\rVert$$, which can vary as either norm changes even when $$\eta$$ is fixed. Decoupled weight decay,

$$
w^+=(1-\eta\lambda)w-\eta u,
$$

also changes the weight norm and thereby can affect later directional step sizes. The ratio $$\eta\lVert u\rVert/\lVert w\rVert$$ describes only the update term, not the full displacement with decay. Hyperball normalizes the base optimizer's update and explicitly fixes the norm, reducing dependence on both magnitudes. Which benefit comes from normalization, and which from projection, is a separate question.

## When does projection preserve the whole loss trajectory?

Compare direct relative updates with the same updates followed by projection. Train one parameter block while holding the others fixed. Assume every step has the strict scale-invariance property $$\ell(cw)=\ell(w)$$. Start both paths from the same nonzero initialization, use the same data and $$\eta$$ sequence, and let each update depend only on the current gradient—without momentum, weight decay, or another historical state.

Under these conditions, **the two paths have the same unit direction and loss at every corresponding step**. To show this, first differentiate $$\ell(cw)=\ell(w)$$ with respect to $$w$$ while holding $$c$$ fixed:

$$
c\,\nabla\ell(cw)=\nabla\ell(w)
\quad\Longrightarrow\quad
g(cw)=g(w)/c.
$$

Nonzero gradients at points on the same positive ray therefore have the same unit direction:

$$
\frac{g(cw)}{\lVert g(cw)\rVert}
=\frac{g(w)}{\lVert g(w)\rVert}.
$$

Suppose the two paths currently have the same direction, with weights $$w$$ and $$Rw/\lVert w\rVert$$. Their normalized current gradients agree. Their next weights are respectively

$$
\begin{aligned}
\text{direct relative update:}\quad
&\lVert w\rVert\left(
\frac{w}{\lVert w\rVert}
-\eta\frac{g(w)}{\lVert g(w)\rVert}
\right),\\[0.8em]
\text{projected update:}\quad
&R\,\mathrm N\!\left(
\frac{w}{\lVert w\rVert}
-\eta\frac{g(w)}{\lVert g(w)\rVert}
\right).
\end{aligned}
$$

The expression inside parentheses is identical. Both next weights are therefore on the same positive ray: the first keeps its new length, while the second restores radius $$R$$. By induction from the shared initialization, their unit directions continue to agree. Scale invariance then makes their losses agree at every step. If a gradient is zero, both are zero along that ray; define both methods to skip the update.

In this deliberately restricted training problem, direct relative updates already preserve the directional recursion. Projection fixes the radius but does **not** further improve the loss trajectory.

## Revisiting SGD: how the norm affects rotation

The preceding conclusion depends on the update rule as well as the objective. Even when $$\ell(cw)=\ell(w)$$, we have $$g(cw)=g(w)/c$$. Ordinary SGD with a fixed numerical learning rate therefore produces a step $$1/c$$ as long at $$cw$$, while the weight itself is $$c$$ times as long. Its relative step length—and, with perpendicular gradients, the tangent of its rotation angle—shrinks by $$1/c^2$$.

An objective can ignore the current weight norm while its optimizer still responds to that norm. Parameters with the same prediction can then follow different training paths. A relative update normalizes away gradient magnitude and scales step length with the current weight length, keeping their ratio fixed under this transformation.

![How absolute and relative updates respond to weight norm]({{ '/assets/img/blog/relative-updates/en/blog2-absolute-and-relative-angle.png' | relative_url }})

In the left diagram, two equal-length steps start from weights of different lengths; the longer weight turns through a smaller angle. In the right diagram, step length grows in proportion to weight length, so the two right triangles have the same opposite-to-adjacent ratio and the same rotation. This is a way to remove the norm effect on step size without locking the norm.

## Where can actual training paths diverge?

The identical-trajectory argument used strict scale invariance and a normalized *current* gradient. If projection helps in a practical setting, look for the point at which the two paths cease to satisfy those assumptions.

### Historical state

Momentum mixes current and past gradients. If the paths' norm ratios vary across steps, their past gradients receive different scaling factors. A single factor can no longer be pulled out of the entire accumulated state; the relative weights of past gradients may change, and normalizing the resulting update need not recover the same direction. Projection can thus affect future updates through the state recursion even though it preserves the temporary point's direction at the current step.

### Model computation

If $$\ell(cw)=\ell(w)$$ fails, projecting $$v$$ may directly change its loss:

$$
\ell(v)\ne\ell\!\left(R\mathrm N(v)\right).
$$

This is a change to the actual parameter under the same loss, unlike Part I's reparameterization with a compensating forward computation. Projection may then change both the next prediction and the next gradient.

### Step schedules

A conventional optimizer's learning rate, Hyperball's pre-projection $$\eta$$, and the actual post-projection relative displacement are different quantities. Giving two methods the same numerical learning-rate schedule does not ensure the same sequence of angular steps. If an experiment changes effective step size, its schedule, and the norm constraint together, final loss alone cannot attribute a benefit to the hypersphere. Compare actual relative displacements and AUS first, then examine model computation and historical state.

## Separating step control from the norm constraint

Relative updates let $$\eta$$ directly specify each step's length as a fraction of the current weight length. Under a strictly scale-invariant objective and current-gradient-only updates, using the same $$\eta$$ sequence, projection preserves the same direction and loss trajectory. In that case, relative step control has already been supplied by the update rule; fixing the norm adds no loss decrease.

The two requirements in Part I address how updates correspond when parameter coordinates change and how they respond when the entire loss is rescaled. This article adds that, even if current loss is independent of weight norm, ordinary SGD's future steps can depend on that norm. Relative updates remove this dependence in the history-free setting analyzed here. **Controlling relative step length does not require a fixed norm.** When a fixed-norm method yields an additional benefit, the explanation must involve what projection changes in model computation, optimizer state, or the effective step sequence.

## References

- Su Jianlin, [“From Parameter Symmetry to Effective Learning Rate”](https://kexue.fm/archives/11985).
- Hunyuan Pretrain Team, [“From LR to ELR: A Better Heuristic for Pretraining Dynamics”](https://hy.tencent.com/research/elr?langVersion=zh).
- Fox, [“An Introduction to Scale Invariance”](https://happyfox.dev/blog/attention-update-geometry/).
- Wen et al., [“Fantastic Pretraining Optimizers and Where to Find Them II: Hyperball Optimization”](https://arxiv.org/html/2606.16899v2).
- Xiao et al., [“Hyperball May Not Be a Free Lunch”](https://arxiv.org/html/2607.22444v1).
- Yuan et al., [“HyperTransfer: Understanding the Equivalence between Base Optimizer and Hyperball”](https://arxiv.org/html/2609.07017v1).
<!-- article-source:end -->
