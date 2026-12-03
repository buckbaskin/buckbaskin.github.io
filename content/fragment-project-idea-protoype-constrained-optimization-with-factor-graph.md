---
Title: Project Idea: Prototype Constrained Optimization with Factor Graph
Category: Building
Tags: Fragment, Research, Optimization
Date: 2026-12-02
Updated: 2026-12-02
Summary: See if I can achieve a simpler optimization structure with the same constraint outcome
Status: Hidden
---

The paper [Handling Constrained Optimization in Factor Graphs for Autonomous
Navigation -
Review]({filename}/handling-constrained-optimization-in-factor-graphs-for-autonomous-navigation-review.md)
applies the constraint variables update separately from the Lagrange Multiplier
factors separately. It’s not fully clear why. Maybe you keep each separate so
you’re updating in a “linear” regime one variable at a time. I guess iterative
least squares somewhat assumes a linear system, although they also mention a
linearization step.

It seems intuitively to me like we could set this up with something a little more straightforward than my understanding of their method, but maybe I’m also not fully understanding the complexity of actually condensing the idea to the implementation.

- Maybe the resolution is to try and implement a v_max and w_max constraint to a factor graph like they describe


Related Posts:

- [Handling Constrained Optimization in Factor Graphs for Autonomous Navigation - Review]({filename}/handling-constrained-optimization-in-factor-graphs-for-autonomous-navigation-review.md)
