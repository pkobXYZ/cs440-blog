---
layout: post
title: "Passive Data-Plane Telemetry to Mitigate Long-Distance BGP Hijacks"
date: 2026-11-24
paper_authors: "S. Sengupta, H. Kim, D. Jubas, M. Apostolaki, J. Rexford"
paper_venue: "NINeS 2026"
paper_url: "https://nines-conference.org/papers/p014-Sengupta.pdf"
week: 9
tags: [bgp, routing, telemetry, security]
---

## Key Idea

BGP hijack attacks are a big problem that have caused many security incidents
in recent years. There have been many techniques developed to try and detect
these attacks, each with limitations. This paper introduces HiDe, a new passive
data-plane method that detects attacks by measuring RTT.

## Critique

Couldn't an attacker simply use a proxy located geographically closer to the
target to perform the attack? This would allow the attacker to create a smaller
RTT that HiDe would not be able to detect. The paper explicitly scopes itself
to long distance attacks, but this is a real limitation regardless.

## Connections

Like in [Waiting for QUIC]({{ site.baseurl }}{% post_url 2026-10-20-waiting-for-quic %}), the paper infers network behavior passively through
regular traffic. Both also look at malicious traffic, though for different reasons.
Additionally, my critique harkens back to [Understanding Partial Reachability in the Internet Core]({{ site.baseurl }}{% post_url 2026-10-01-partial-reachability %}),
since both papers deal with how the location of an observer affects visibility in
measurement of network behavior. Both papers have to deal with gaps in what can be
detected.
