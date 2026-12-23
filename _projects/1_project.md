---
layout: page
title: Mining Mines
description: "Training and evaluating models to detect mining activity from satellite-derived features in Eastern Congo."
importance: 11
category: work
status: "Collaborative research prototype"
stack: "Landsat · PySpark · random forests · geospatial ML"
github: https://github.com/jialeCharloote/Mining-Mine
img: /assets/img/mine_5.9487789185563_-1.916576954470561.jpg
related_publications: false
---

## Original team website

The [original Mining Mine team website](https://mining-mine.github.io/) includes satellite-image examples, an overview of the approach, and benchmark visualizations. It presents the team's Ghana work; the Eastern Congo research described below is documented in the linked repository.

<figure>
  <img src="/assets/img/mine_5.9487789185563_-1.916576954470561.jpg" alt="Satellite view of mining activity from the original Mining Mines project portfolio" style="display:block;width:100%;max-width:720px;height:auto;margin:auto" loading="lazy">
  <figcaption>Satellite imagery from the original project portfolio. More examples and visualizations are available on the team website.</figcaption>
</figure>

## The problem

Mining activity can be difficult to map in regions with limited reporting. Our team studied whether satellite-derived vegetation changes and geographic context could help identify mining activity in Eastern Congo.

## My contribution

I focused on **model training, performance analysis, and visualization**, comparing logistic regression, random forest, and neural network models. The broader team built the Landsat collection and feature-processing workflow using AWS, distributed computing, and PySpark. Satellite collection and preprocessing were collaborative work, not solely my implementation.

## Approach and results

The project combined vegetation-change features with distances to roads, waterways, protected areas, and villages. Labels used proximity to known IPIS mine locations, with separate 1 km and 5 km schemes.

The random forest achieved **87.4% test accuracy with 1 km labels** and **83.4% with 5 km labels** in the project's evaluation. These results depend on the chosen proximity labels and test split; they do not establish precise mine boundaries or performance in a new geographic region.

## What this demonstrates

This project connects a domain problem to feature-based machine learning, model comparison, and interpretation. It is a research prototype; validating geographic generalization and designing a repeatable monitoring workflow would be subsequent steps.

[Read the code, evaluation tables, and team contributions](https://github.com/jialeCharloote/Mining-Mine).
