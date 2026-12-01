---
Title: Factor Graph and Map Reduce
Category: Building
Tags: Fragment, Research, Factor Graph, Map Reduce
Date: 2026-11-29
Updated: 2026-11-30
Summary: Can you partition a factor graph problem, then solve so that the solution is a function of the initial state? This would enable horizontally mapping the factor graph into subproblems and then reducing them together later
Status: Hidden
---

### Idea: Can you partition a factor graph problem, then solve so that the solution is a function of the initial state?

This would enable horizontally mapping the factor graph into subproblems and then reducing them together later

- e.g. break the problem down into 4 problems [map], then solve the last 3 problems with the solution a function of the initial state, then solve the first one, which gives the solution that’s the input to the second one, which gives the input to the third, which gives the input to the 4th and that reduces to the final answer
Hypothesis: is the problem more tractable if you provide a fixed region where the unknown could be in? Say you condition the solution to be in the region of a previous iteration’s solution?
- This seems like it could be liable to get stuck in a local minima
Hypothesis: If you can partition an arbitrary number of times, this could mean that you could do a swarm optimization of multiple factors, first finding a solution that works for a somewhat arbitrary input, then looking at the solution space of the input that it’s connected to, re-solve for a reduced solution, then repeat. Concept: each input is a space of possible inputs, each solution is a space of possible solutions, and through iteration you try to converge to the [smallest?] ending answer that gives you the final one. But because each one is only dependent on the space of possible answers from the previous iteration (and not the current one) you can run in parallel.
- Hypothesis to the Hypothesis: This seems like it’d extend nicely to particle representations of the distributions?
    - Maybe this is “kind of” the thesis of path integral particle filtering, which would be treating each particle as a path through the distribution represented by the factor graph and then pruning the ones with low probability. The thing I like less about that mental model is that it has lots of dependencies along the chain and I’d like to avoid dependencies.


Related Posts:

- [Factor Graphs and GTSAM - Review]({filename}/factor-graphs-and-gtsam-review.md)
