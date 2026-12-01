---
layout: post
title: "Who Holds the Steering Wheel? Opacity and Consolidation in CDN Replica Selection"
date: 2026-12-01
paper_authors: "R. Kumar, F. E. Bustamante, M. Flores"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p023-Kumar.pdf"
week: 10
tags: [cdn, dns]
---

## Key Idea

The paper looks at how Content Delivery Networks select which server should
deliver content AKA replica selection. CDNs rarely disclose their process
for accomplishing this. This paper aims to figure out how popular CDNs perform
replica selection using patterns in latency when switching the DNS resolver while
keeping the client the same. As DNS resolvers become more concentrated among a few
companies, replica selection has broad implications on the future of the internet.

## Critique

The paper is good and provides an interesting look into an area that's kept secret.
I suppose the main critique would be whether or not RTT is actually a reliable way
to figure out the replica selection mechanism. There are *many* variables that can
effect RTT and the paper uses a very small number of CDNs to establish ground truth.

## Connections

The clearest connection is with [Passive Data-Plane Telemetry to Mitigate Long-Distance BGP Hijacks]({{ site.baseurl }}{% post_url 2026-11-24-passive-data-plane-telemetry %}),
which introduces HiDe and uses RTT as a measure to detect phenomenon. Both papers have to contend
with whether or not RTT is a good measure to accomplish their goals.

Additionally, one can draw connections to [Waiting for QUIC]({{ site.baseurl }}{% post_url 2026-10-20-waiting-for-quic %}), which also seeks to
uncover information that network operators try to hide. Again, both papers are taking
a "shot in the dark." There is no definitive way to prove their findings are 100% correct.
