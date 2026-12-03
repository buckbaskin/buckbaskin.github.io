---
Title: Solver To Find Equivalent Faster Factor Graphs
Category: Building
Tags: Fragment, Research, Factor Graphs, Compiler
Date: 2026-12-02
Updated: 2026-12-02
Summary: Use a solver or compilation structure to find equivalent factor graphs that are faster to compute. Consider ahead-of-time (AOT) optimizations and just-in-time (JIT) optimizations.
Status: Hidden
---

**Idea**: Solver to find equivalent factor graphs that are faster to compute or
optimize. One category of optimizer for offline "global" optimization
(analogous to Ahead Of Time Compilation) and one category of optimizer for
online local optimizations (analogous to Just In Time JIT compilation).

- Hypothesis: First prove out that an ahead of time compilation step can improve the factor graph, then show that you can perform the optimization and run the factor graph in a shorter time to prove out the JIT use case

Paper to Read:

- [Equality constrained linear optimal control with factor graphs](https://arxiv.org/pdf/2011.01360). Which uses a solver to idenitfy the minimal set of constrained variables?


Related Posts:

- [Handling Constrained Optimization in Factor Graphs for Autonomous Navigation - Review]({filename}/handling-constrained-optimization-in-factor-graphs-for-autonomous-navigation-review.md)
