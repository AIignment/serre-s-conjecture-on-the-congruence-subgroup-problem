---
id: "prog:serre-s-conjecture-on-the-congruence-subgroup-problem"
type: program
slug: "serre-s-conjecture-on-the-congruence-subgroup-problem"
title: "Serre's congruence subgroup conjecture"
category: "Algebra, representation & category theory"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/serre-s-conjecture-on-the-congruence-subgroup-problem/"
repo: "https://github.com/AIignment/serre-s-conjecture-on-the-congruence-subgroup-problem"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Serre's congruence subgroup conjecture

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/serre-s-conjecture-on-the-congruence-subgroup-problem/)

Let K be a global field (a number field or the function field of a curve over a finite field), G an absolutely almost simple simply connected algebraic K-group, and S a finite nonempty set of places of K containing every archimedean place when K is a number field. Put r_S(G) = sum over v in S of rank_{K_v}(G), and let C^S(G) be the kernel of the natural surjection from the profinite completion of G(O_S) (S-arithmetic topology) onto its S-congruence completion. Prove Serre's congruence subgroup conjecture: (a) if r_S(G) >= 2 and rank_{K_v}(G) > 0 for every nonarchimedean v in S, then C^S(G) is finite; (b) if r_S(G) = 1, then C^S(G) is infinite. The case r_S(G) = 0 (finite G(O_S), trivial kernel) is excluded. Finiteness of C^S(G) is the assertion; triviality is a stronger statement not required. Which specific groups remain unsettled is status information, not part of the target.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/pm-108-formalize|Formalize Serre's congruence subgroup conjecture in Lean 4]] `verified` · w20
- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/pm-108-frontier|Map barriers, subcases & attack frontier for Serre's congruence subgroup conjecture]] `verified` · w30
- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/frt_7940b0a0156d|Push the frontier: Serre's congruence subgroup conjecture]] `verified` · w60
- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/task_5ef86ab31a2651be|Compute the Lie bracket on successive principal congruence layers]] `verified` · w10

<!-- agihome:end -->

## Notes
