---
id: "pm-108-formalize"
type: step
program: "serre-s-conjecture-on-the-congruence-subgroup-problem"
title: "Formalize Serre's congruence subgroup conjecture in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/serre-s-conjecture-on-the-congruence-subgroup-problem/#step-pm-108-formalize"
tags:
  - agihome/step
  - agihome/program/serre-s-conjecture-on-the-congruence-subgroup-problem
  - agihome/status/verified
---

# Formalize Serre's congruence subgroup conjecture in Lean 4

Program: [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/index|Serre's congruence subgroup conjecture]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Serre's congruence subgroup conjecture: Let K be a global field (a number field or the function field of a curve over a finite field), G an absolutely almost simple simply connected algebraic K-group, and S a finite nonempty set of places of K containing every archimedean place when K is a number field. Put r_S(G) = sum over v in S of rank_{K_v}(G), and let C^S(G) be the kernel of the natural surjection from the profinite completion of G(O_S) (S-arithmetic topology) onto its S-congruence completion. Prove Serre's congruence subgroup conjecture: (a) if r_S(G) >= 2 and rank_{K_v}(G) > 0 for every nonarchimedean v in S, then C^S(G) is finite; (b) if r_S(G) = 1, then C^S(G) is infinite. The case r_S(G) = 0 (finite G(O_S), trivial kernel) is excluded. Finiteness of C^S(G) is the assertion; triviality is a stronger statement not required. Which specific groups remain unsettled is status information, not part of the target.

## Dependencies

### Unlocks

- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/pm-108-frontier|Map barriers, subcases & attack frontier for Serre's congruence subgroup conjecture]]
- [[programs/serre-s-conjecture-on-the-congruence-subgroup-problem/frt_7940b0a0156d|Push the frontier: Serre's congruence subgroup conjecture]]

<!-- agihome:end -->

## Notes
