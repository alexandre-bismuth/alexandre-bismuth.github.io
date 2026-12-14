---
title: "Rumi: A Daily Front Page of arXiv Papers for Every Researcher"
date: 2026-12-14
tags: []
categories: ["Machine Learning"]
author: ["Alexandre Bismuth", "Jackson Isidor", "Rachel Wang", "Iris Wu"]
description: "AC215 final project at Harvard: a deployed platform that places each day's arXiv papers and each researcher on one similarity map to build a personal front page."
summary: "AC215 final project at Harvard University. Rumi embeds each day's machine learning papers from arXiv and each researcher's own context on one similarity map, then serves every researcher a front page of the papers closest to their work, with summaries, discussion and a chat on every paper."
cover:
    image: "cover.jpg"
    alt: "A student typing on a laptop, with the words The life of a good (and busy) student and the Rumi logo"
---

---

<div class="buttons" style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:10px;margin:14px 0 10px 0;">
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://getrumi.me"><span class="button-inner">Try Rumi</span></a>
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://youtu.be/lEwjihS3ShY"><span class="button-inner">Demo video</span></a>
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://github.com/alexandre-bismuth/AC215_Rumi"><span class="button-inner">Code</span></a>
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://harvard-iacs.github.io/AC215-Projects/projects/ac215-fall-2026/rumi/"><span class="button-inner">Showcase article</span></a>
</div>

---

##### Overview

In 2026, researchers face a new challenge: filtering the noise. In five arXiv categories related to machine learning, about 500 new papers appear every day, and on December 9th there were 557. Literature reviews and exploratory reading are drowning in them, and related work gets harder to find. Our time and energy do not scale like the number of publications, which creates a paradox: the more there is to read, the less we read and learn. We cope in other ways, through a few accounts followed on X, Slack channels where people relay interesting papers, or informal discussions. This is far from ideal, as it favours the papers with the loudest titles rather than those of the highest quality or relevance.

The project takes its name from a quote credited to the Persian poet Rumi: "The art of knowing is knowing what to ignore." We built a tool that knows you, knows all of the latest research publications as well as what has been said about them, so that it can do the ignoring for you. Rumi places each day's papers and each researcher on one similarity map, and gives every researcher a front page of the papers closest to their work.

---

##### A researcher-centred platform

Rumi is built around quality and ease of use. Signing in with Google or GitHub takes two clicks, and setting up a profile then takes about a minute. A researcher can connect their GitHub repositories, Notion workspace, Obsidian folder, Slack channels or Semantic Scholar profile, upload any file, and describe their research and interests in a few sentences.

<figure style="margin:10px auto;text-align:center;">
  <img src="app-onboarding.png" alt="Setting up your profile: documents, accounts and a few sentences" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Setting up a profile: documents, accounts and a few sentences.</figcaption>
</figure>

---

##### The daily feed

Every morning, Rumi shows each researcher a front page made of three parts:

+ **The papers that fit your work**, each with a one-line headline, a short summary, and the reason it is there.
+ **What people are saying**, when a paper is being discussed on Hacker News.
+ **A chat on every paper**, to ask what it means for your own research.

A thumbs up or down on any paper changes what Rumi picks from the next morning on. Twice a week, on Mondays and Fridays, Rumi also emails the best of what arrived since the last email, so that a researcher stays on top of new work even in a busy week.

<figure style="margin:10px auto;text-align:center;">
  <img src="app-home.jpg" alt="A front page on getrumi.me" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">A front page on getrumi.me.</figcaption>
</figure>

<figure style="margin:10px auto;text-align:center;">
  <img src="app-chat.png" alt="Asking a paper's chat how it relates to your own research" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Asking a paper's chat how it relates to your own research.</figcaption>
</figure>

---

##### How it works

Rumi creates a map of the latest research. Every morning, it downloads the day's new papers from arXiv, cuts each one into chunks, and places every chunk on a similarity-based map. Researchers are then placed on that same map given their personal context, and a user's front page displays the papers closest to their work. Every vote moves their location on the map towards the papers they like.

<figure style="margin:10px auto;text-align:center;">
  <img src="how-rumi-works.png" alt="arXiv, the map of the day's research, and one front page per researcher" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">arXiv, the map of the day's research, and one front page per researcher.</figcaption>
</figure>

The map is rebuilt every morning. At 8:03, Cloud Scheduler starts a chain of jobs on Google Cloud: download, convert, embed, store. Converting PDFs is the first step, so it is parallelised across four machines.

<figure style="margin:10px auto;text-align:center;">
  <img src="morning-run.png" alt="The morning run" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">The morning run.</figcaption>
</figure>

The website and its API run on a Kubernetes cluster, which adds copies of the API, up to six, when the load grows. The API reads the map from Postgres, places new profiles with the same GPU model, and asks Gemini for headlines, summaries and chat answers. GitHub Actions tests every change and deploys it once merged, and a retrained model replaces the current one only if it does better on researchers it never saw. A dashboard and eleven alerts tell us when something breaks.

<figure style="margin:10px auto;text-align:center;">
  <img src="google-cloud.png" alt="Rumi on Google Cloud" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Rumi on Google Cloud.</figcaption>
</figure>

---

##### Results

We report statistics on the platform's ranking quality, speed and cost.

| What we measured | Result |
|---|---|
| Ranking score on held-out researchers | 0.857 NDCG@5 (random: 0.684) |
| Semantic search across 800 papers | 0.17 s and $0.00004 per request |
| Gemini reading all 800 abstracts | 35 s and $0.35 per request |
| Load test, 20 users at once | Front page median latency 0.10 s, 0 failures in 1,311 requests |
| Morning cloud run | About 60 minutes |

---

##### What we learned

+ **In-context search is as good as RAG, but more expensive.** Gemini reading every abstract ranked no better than one vector search, at about 9,000 times the cost.
+ **Monitoring is crucial.** Production errors are frequent: arXiv rate limits, a 1,099-paper day timing out, cancelled database queries, and no GPU for retraining. Each one emails us an alert, which helps us find the root cause and fix it durably.
+ **Build a platform that scales.** Kubernetes runs 2 to 6 copies of the API as load changes, and 30,000 test requests scaled it to 6 in 52 seconds. The morning run splits its slowest step over four machines.

---

##### The impact

Rumi turns an hour of scrolling into a few minutes of reading. A PhD student gets the three papers that touch their thesis this week. A busy researcher walks into a meeting able to say, "Have you seen this? It looks like it applies to what we are doing."

Rumi is live at [getrumi.me](https://getrumi.me): sign in, take a minute to connect your work, and read tomorrow's research without the fear of missing out.
