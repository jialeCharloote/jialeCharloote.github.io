---
layout: page
title: "AI Daily — Bilingual Research Briefing"
description: "An open-source adaptation combining source selection, bilingual communication, and automated cloud publishing."
importance: 2
category: applied-ai
status: "Open-source adaptation · published archive"
stack: "Python · RSS / Atom · OpenAI API · GitHub Actions · GitHub Pages"
github: https://github.com/jialeCharloote/ai-daily-page
demo: https://jialecharloote.github.io/ai-daily-page/
demo_label: Read a report
related_publications: false
---

<div class="homepage-actions">
  <a href="https://jialecharloote.github.io/ai-daily-page/">Read the published report</a>
  <a href="https://jialecharloote.github.io/ai-daily-page/archive/">Browse the archive</a>
  <a href="https://github.com/jialeCharloote/ai-daily-page/tree/main/automation">View the publishing workflow</a>
</div>

## The problem

Following AI research across company blogs, newsletters, YouTube, and social feeds creates two problems: too much material to read, and too little visibility into what was filtered out. I adapted an open-source briefing workflow to fit my bilingual reading habits and make those editorial decisions easier to inspect.

## My contribution

Building on [jazzleg66/AI-Daily](https://github.com/jazzleg66/AI-Daily), I extended the source collection and filtering logic and published a separate [report archive](https://github.com/jialeCharloote/ai-daily-page). My earlier collection changes are in the [`feat/chinese-sources` branch](https://github.com/jialeCharloote/AI-Daily/tree/feat/chinese-sources); the current cloud publisher lives in the separate report repository:

- **Broader source coverage.** Added Chinese AI labs and research-focused sources, with Chinese keyword support and an allowlist for official lab accounts.
- **More precise filtering.** Replaced short-acronym substring matching with word-boundary rules so a term such as “AI” does not match an unrelated word containing the same letters.
- **Auditable exclusions.** Retained filtered posts with explicit status fields instead of silently discarding them, making false negatives available for review.
- **Balanced selection.** Added per-account caps so a prolific source cannot dominate a briefing, and separated market posts from the AI section.
- **Operational clarity.** Added a fail-fast dependency check for the social-feed collector and dual-timezone issue timestamps in the report template.

## Research and editorial approach

The aim is to make a short reading list useful without overstating what its sources establish.
I prioritize primary announcements, link each item to its source, and distinguish company claims
from interpretation. A video title is a reading lead, not evidence that its claims have been verified.
Missing sources are disclosed rather than treated as a quiet news day.

The briefing is AI-assisted and adapted from an open-source workflow. My contribution focuses
on source selection, transparent filtering, and a readable bilingual report. It brings together research communication, software development, and the practical work of maintaining a published product.

## How it works

<ol class="project-workflow">
  <li><strong>Collect</strong><span>Gather dated source material from public news feeds and YouTube RSS. Social-feed collection is part of the earlier adaptation; X is not configured in the current cloud edition.</span></li>
  <li><strong>Validate &amp; filter</strong><span>Apply publication-date windows, relevance rules, source limits, and explicit inclusion statuses.</span></li>
  <li><strong>Compose</strong><span>Use the AI-assisted workflow to prepare English and Chinese summaries with links back to the source material.</span></li>
  <li><strong>Publish &amp; archive</strong><span>Render a static HTML edition and retain dated reports on GitHub Pages.</span></li>
</ol>

The upstream project provides the core collection and briefing workflow, including publication-date checks and bilingual templates. My contribution focuses on source coverage, filtering, inspection, and the published reading experience.

## Publishing reliability

The current publisher runs in GitHub Actions at 08:23 Pacific time, with no local computer
required. It checks source dates and collection status, prepares structured bilingual briefs,
and generates separate illustrations for the Spotlight and YouTube sections using a rotating
style library. Completed work is cached so ordinary reruns do not repeat successful model calls.

After deployment, the workflow verifies the live homepage, dated archive, and both image files.
If generation fails, the last successful edition stays online and the run reports a failure.
Source coverage remains visible in each report; GitHub scheduling can be delayed, so the
masthead and run history show actual publication times.

## What you can inspect

The public report includes language switching, source links, edition timestamps, and source-availability notes. Historical editions are available in the archive. Check the report masthead for the current edition date and its coverage notes for unavailable sources. The archive is a working output of the project, not a claim of uninterrupted daily operation.

A useful next evaluation would label retained and excluded posts, measure relevance precision and recall, and track successful collection by source. The status fields make that evaluation possible; no measured quality improvement is claimed here.

## Credits

Adapted from **jazzleg66/AI-Daily**, licensed under MIT. The original collection and briefing framework belongs to its upstream contributors. My modifications and the separate publication repository are linked above.
