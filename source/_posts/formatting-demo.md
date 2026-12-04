---
title: 排版示例：公式、代码与图片
date: 2026-12-04 10:00:00
categories:
  - 博客
mathjax: true
---

这篇文章用线性回归为例，展示博客中如何排版公式、代码和图片。

## 数学公式

线性回归用输入 \(x\) 预测输出。下面是均方误差：

{% raw %}
\[
\mathcal{L}(\theta) = \frac{1}{N}\sum_{i=1}^{N}\left(f_\theta(x_i)-y_i\right)^2
\]
{% endraw %}

其中 N 是样本数，y 是真实值。公式使用 LaTeX 语法书写。

## Python 代码

下面用 PyTorch 写一个最简单的线性回归模型：

```python
import torch
from torch import nn

model = nn.Linear(1, 1)
x = torch.tensor([[1.0], [2.0], [3.0]])
prediction = model(x)

print(prediction)
```

## 图片

下面这张示意图展示数据经过模型得到预测的过程：

![数据、模型与预测的示意图](/pages-demo/images/data-to-prediction.svg)

*图：从输入数据到模型预测。*

## 混合排版

文章里可以先解释一个概念，然后给出公式和代码，最后用图片帮助读者理解。以后你写机器学习、强化学习和机器人相关笔记，也可以按照这样的方式组织内容。
