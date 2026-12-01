---
Title: How to do uncertain association in a factor graph
Category: Building
Tags: Fragment, Research, Factor Graph
Date: 2026-11-29
Updated: 2026-11-30
Summary: Motivating Question: How do you encode that the place recognition / loop closure might not be accurate? e.g. in a grid world without many unique features, you may only sometimes identify the correct loop closure.
Status: Hidden
---

### Idea: How to do uncertain association in a factor graph

**Q**: How do you encode that the place recognition / loop closure might not be
accurate? e.g. in a grid world without many unique features, you may only
sometimes identify the correct loop closure.

- **Hypothesis:** The probability of correctly identifying the loop closure can be estimated by the K-nearest-neighbors of the currently observed vector. The most likely loop closure is the single hypothesis for loop closure.
    - If you look at the top 5 you can calculate something like a [Gini Coefficient](https://en.wikipedia.org/wiki/Gini_coefficient) where the probability of the loop closure is low if all of the top 5 have about the same distance then it’s low probability but if one is obviously the only close case then it’s high probability.
    - This top N match would suggest doing a weighted set of factors where you want to pick the best of N loop closure, but might also think that transitorily there are 2 or more cases with similar probability
- **Hypothesis:** pick a vector space such that a human doing a SE(3) rotation and translation (affine translation) would think small distances look the same and a non-matching rotation doesn’t look the same. Maybe do something like a RANSAC minimization of the visual projection onto a view sphere, etc to quantitatively do that? What about views of things that are conceptually close but maybe not visually aligned [e.g. very large rotation around a building that’s illuminated differently because of low sun angle]?
- **Question**: How could you include loose topographical constraints here? Especially if you have multiple hypothesis for how the topographical connects without a clear metric connection (e.g. you don’t observe many landmarks for a while so you only have maybe very biased/noisy odometry to connect)

**Concept**: add a variable that represents a decision between 1 of 2 or 1 of N
associations, then do multiple directed edges from observation to robot state.
Optimize the decision variable towards picking one association. When multiple
are probable, you optimize the joint probability of the observations via the
factor graph. As one becomes most probable, you're optimizing as if that
association is most certain.

- Risk: Multiple local minima, convergence of factor graph solver
- Risk: Compute time


Related Posts:

- [Factor Graphs and GTSAM - Review]({filename}/factor-graphs-and-gtsam-review.md)
