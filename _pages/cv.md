---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Experience

* **Data & ML Engineer** — Cometa
  * AI Product Engineering
  * Building intelligent products and data-driven solutions

## Education

* Electronic Engineering — Universidad de Ingenieria y Tecnologia (UTEC), Lima, Peru

## Technical Skills

* **Languages**: Python, JavaScript, TypeScript, Dart, C
* **ML / AI**: Computer Vision, Deep Learning, Time Series Forecasting, NLP
* **Frameworks**: Django, Flask, Node.js, Flutter
* **DevOps**: Docker, Nginx, PostgreSQL, CI/CD
* **Tools**: Git, Jupyter Notebooks, Linux

## Projects

  <ul>{% for post in site.portfolio %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
