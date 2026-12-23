---
layout: archive
title: "Papers"
permalink: /papers/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

## Journal Articles

1. **Li, D.** A Proposed Ehrenfeucht-Fraïssé Game Model for Natural Language Processing Generative Adversarial Networks. *Anthós*, *14*(1), 68–80, 2025.

## Preprints/Working Papers

1. **Li, D.** Two-Sided L-BFGS: Safeguarded Quasi-Newton Optimization with Convergence Rates for Ill-Conditioned Problems. [online] arXiv 2612.36017. Available at: https://arxiv.org/abs/2612.36017. 2026. Target Venue: [SIAM Journal on Scientific Computing (SISC)](https://www.siam.org/publications/siam-journals/siam-journal-on-scientific-computing/).
2. **Li, D.** ADACT: PDE-Constrained Thermal Hardware/Software Co-Design Adjoint-Driven Optimal Control via Finite Difference Discretization. [online] arXiv 2610.35569. Available at: https://arxiv.org/abs/2610.35569. 2026.
3. **Li, D.** Q-MINO: A Minimal-Norm Method for Quantization-Aware Training. [online] arXiv 2610.00738. Available at: https://arxiv.org/abs/2610.00738. 2026.
4. **Li, D.** Toward Well-Posed Problems in the Social Sciences: Hadamard’s Criteria as Epistemic Guardrails. [online] arXiv 2609.22321. Available at: https://arxiv.org/html/2609.22321v1. 2026. Under review at [Quality & Quantity](https://link.springer.com/journal/11135).
5. **Li, D.** On the Condition Number Upper Bound of the L-BFGS Inverse Hessian Approximation Matrix with a Two-Sided Geometric Envelope Safeguarding Mechanism. [online] arXiv 2607.05836. Available at: https://arxiv.org/abs/2607.05836. 2026. Submitted as a Contributed Lecture at [SIAM Conference on Applied Linear Algebra (LA27)](https://www.siam.org/conferences-events/siam-conferences/la27/).
6. **Li, D.** and Daescu, D.N. A Unified Lyapunov-IQC Framework for Uniform Stability of Smooth Quadratic First-Order Accelerated Optimizers. [online] arXiv 2605.08488. Available at: https://arxiv.org/abs/2605.08488. 2026.

## In Preparation

1. **Li, D.** and Kravitz, H. A Disciplined Saddle Programming Formulation of Godunov's Scheme. In Preparation. Target Venue: [The 25th International Conference of Numerical Analysis and Applied Mathematics (ICNAAM 2027)](https://icnaam.org/).
2. **Li, D.** DORM L-BFGS: A Diagonally-Scaled Optimal Recursive Momentum Multi-Batch Quasi-Newton Method Without Full-Batch Gradient Snapshots or Sample Overlap. In Preparation. Target Venue: [Transactions on Machine Learning Research (TMLR)](https://jmlr.org/tmlr/).
3. **Li, D.** NL-ADACT: Nonlinear Adjoint-Driven Thermal Hardware/Software Co-Design via Reduced-Order Model Predictive Control. In Preparation. Target Venue: [66th IEEE Conference on Decision and Control (CDC 2027)](https://cdc2027.ieeecss.org/).


{% include base_path %}

<!-- New style rendering if publication categories are defined -->
{% if site.publication_category %}
  {% for category in site.publication_category  %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
        <h2>{{ category[1].title }}</h2><hr />
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endif %}



