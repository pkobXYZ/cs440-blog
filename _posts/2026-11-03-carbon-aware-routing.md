---
layout: post
title: "Exploring the Benefits of Carbon-Aware Routing"
date: 2026-11-03
paper_authors: "S. El-Zahr, P. Gunning, N. Zilberman"
paper_venue: "ACM CoNEXT 2023"
paper_url: "https://dl.acm.org/doi/10.1145/3629165"
week: 6
tags: [routing]
---

## Key Idea

Papers in the past have focused on energy efficient networks, but few
have considered environmental impact. This paper aims to develop an
algorithm for carbon-aware routing. The algorithm, CATE, is a heuristic
algoorithm that uses carbon intensity and router energy measurements to
accomplish this task.

## Critique

Not so much a criticism, but I would be curious to see how this paper
holds up under the ongoing AI boom. Are the benefits of carbon aware
routing miniscule now? A lot has changed since being published in
2023, I would like to see work on the bigger picture on "green"
networking/computing today.

## Connections

Once again, like in [Unlocking ECMP Programmability for Precise Traffic Control]({{ site.baseurl }}{% post_url 2026-10-08-unlocking-ecmp-prog %})
or [Raha: A General Tool to Analyze WAN Degradation]({{ site.baseurl }}{% post_url 2026-10-06-wan-degradation %}), we come across a paper on
traffic engineering. However, unlike those previous papers, this one doesn't
optimize for speed or reliability. Instead, the paper is solving for a different
problem beyond efficiency, which makes it stand out in that regard.

