---
layout: page
title: Mining Mines
description: "Training and evaluating models to detect mining activity from satellite-derived features in Eastern Congo."
importance: 11
category: research
status: "Collaborative research prototype"
stack: "Landsat · PySpark · random forests · geospatial ML"
github: https://github.com/jialeCharloote/Mining-Mine
related_publications: false
---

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
