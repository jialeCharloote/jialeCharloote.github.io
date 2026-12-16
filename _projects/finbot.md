---
layout: page
title: "FinBot — Financial Sentiment Analysis"
description: "A collaborative ML project spanning financial-news data preparation, LoRA fine-tuning, model evaluation, and a Flask application."
importance: 3
category: applied-ai
status: "Collaborative ML project"
stack: "Python · PEFT / LoRA · Transformers · Flask"
github: https://github.com/jialeCharloote/finbot
related_publications: false
---

<div class="homepage-actions">
  <a href="https://github.com/jialeCharloote/finbot">Explore the code &amp; evaluation</a>
  <a href="https://huggingface.co/jialeCharlotte/finbot">View the model</a>
</div>

## The problem

Financial headlines can imply different things for different companies. FinBot takes a ticker, headline, and article description, then produces a bullish, bearish, or neutral label with a textual explanation.

I developed this project with **Zhilin Zhu**, working across data preparation, model adaptation, evaluation, and the application workflow.

## From dataset to application

- **Prepare the data.** Combined more than 5,700 financial news entries from Polygon and a Kaggle dataset; restructured examples around a single ticker and used stratified train/test sampling.
- **Adapt the model.** Fine-tuned DeepSeek-R1-Distill-Qwen-1.5B using PEFT/LoRA adapters for financial sentiment classification and explanations.
- **Evaluate both outputs.** Assessed classification with precision, recall, and F1, and examined generated explanations with text-generation metrics such as BLEU and BERTScore.
- **Expose a usable interface.** Built a Flask application and an `/analyze` endpoint that return the sentiment and explanation for a supplied news item.

## Results and interpretation

The repository reports **76% precision and 82% recall for the bullish class** on its project evaluation. These are class-specific results, not overall accuracy or evidence of trading performance. The code, evaluation notebook, and model are available for inspection; the Flask app is provided as source rather than an always-on public service.

The project demonstrates an end-to-end ML workflow. A stronger follow-up evaluation would compare against a simple text-classification baseline, use time-based splits with article-level deduplication, and score whether explanations are supported by the input text.
