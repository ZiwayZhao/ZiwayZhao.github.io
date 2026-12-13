---
layout: page
title: Laya
permalink: /projects/laya/
description: Core Contributor · MLX and Core ML on Apple silicon
summary: Tracing numerical differences and testing model behavior across MLX and Core ML.
importance: 3
category: engineering
---

A runtime can load the correct weights and still behave differently from its reference implementation. My work on Laya focused on locating those differences, from model export through inference.

### MLX · isolating numerical differences

I added checks for exported tensors and staged diagnostics to narrow down where outputs diverged. On CPU, I used FP32 intermediate values for attention and the action head. The GPU path kept the requested precision. I also isolated native runtime tests so a failure in one run would be easier to reproduce.

[My MLX changes](https://github.com/mizorewww/laya-mlx/commits/main/?author=ZiwayZhao)

### Core ML · keeping the backends consistent

I adapted computation graphs for the Apple Neural Engine, enabled concurrent inference instances to share a compiled Core ML model, and compared speed and energy use in paired runs.

I also ported three fixes from MLX covering token windows, embedding caches, and routing hints.

[Regression tests and patch](https://github.com/mizorewww/laya-coreml/pull/25) · [My Core ML changes](https://github.com/mizorewww/laya-coreml/commits/main/?author=ZiwayZhao)
