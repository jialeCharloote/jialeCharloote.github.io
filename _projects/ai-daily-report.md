---
layout: page
title: "AI Daily — Bilingual Research Briefing"
description: "An open-source adaptation that turns AI news and social feeds into source-linked English and Chinese briefs, with a published archive."
importance: 2
category: applied-ai
status: "Open-source adaptation · published archive"
stack: "Python · RSS / Atom · filtering · HTML / CSS"
github: https://github.com/jialeCharloote/AI-Daily/tree/feat/chinese-sources
demo: https://jialecharloote.github.io/ai-daily-page/
demo_label: Read a report
related_publications: false
---

<div class="homepage-actions">
  <a href="https://jialecharloote.github.io/ai-daily-page/">Read the published report</a>
  <a href="https://jialecharloote.github.io/ai-daily-page/archive/">Browse the archive</a>
  <a href="https://github.com/jialeCharloote/AI-Daily/tree/feat/chinese-sources">View my source changes</a>
</div>

## The problem

Following AI research across company blogs, newsletters, YouTube, and social feeds creates two problems: too much material to read, and too little visibility into what was filtered out. I adapted an open-source briefing workflow to fit my bilingual reading habits and make those editorial decisions easier to inspect.

## My contribution

Building on [jazzleg66/AI-Daily](https://github.com/jazzleg66/AI-Daily), I extended the source collection and filtering logic and published a separate [report archive](https://github.com/jialeCharloote/ai-daily-page). My changes are in the `feat/chinese-sources` branch:

- **Broader source coverage.** Added Chinese AI labs and research-focused sources, with Chinese keyword support and an allowlist for official lab accounts.
- **More precise filtering.** Replaced short-acronym substring matching with word-boundary rules so a term such as “AI” does not match an unrelated word containing the same letters.
- **Auditable exclusions.** Retained filtered posts with explicit status fields instead of silently discarding them, making false negatives available for review.
- **Balanced selection.** Added per-account caps so a prolific source cannot dominate a briefing, and separated market posts from the AI section.
- **Operational clarity.** Added a fail-fast dependency check for the social-feed collector and dual-timezone issue timestamps in the report template.

## How it works

<ol class="project-workflow">
  <li><strong>Collect</strong><span>Gather source material from RSS/Atom feeds, YouTube, and configured social accounts.</span></li>
  <li><strong>Validate &amp; filter</strong><span>Apply publication-date windows, relevance rules, source limits, and explicit inclusion statuses.</span></li>
  <li><strong>Compose</strong><span>Use the AI-assisted workflow to prepare English and Chinese summaries with links back to the source material.</span></li>
  <li><strong>Publish &amp; archive</strong><span>Render a static HTML edition and retain dated reports on GitHub Pages.</span></li>
</ol>

The upstream project provides the core collection and briefing workflow, including publication-date checks and bilingual templates. My contribution focuses on source coverage, filtering, inspection, and the published reading experience.

## What you can inspect

The public report includes language switching, source links, edition timestamps, and source-availability notes. Historical editions are available in the archive. As checked on December 15, 2026, the latest published edition is **October 29, 2026**; it reports that the X.com fetch failed. The archive is a working output of the project, not a claim of uninterrupted daily operation.

A useful next evaluation would label retained and excluded posts, measure relevance precision and recall, and track successful collection by source. The status fields make that evaluation possible; no measured quality improvement is claimed here.

## Credits

Adapted from **jazzleg66/AI-Daily**, licensed under MIT. The original collection and briefing framework belongs to its upstream contributors. My modifications and the separate publication repository are linked above.
