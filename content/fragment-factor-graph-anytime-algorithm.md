---
Title: Factor Graph as Anytime Algorithms
Category: Building
Tags: Fragment, Research, Factor Graph, Anytime Algorithm
Date: 2026-11-29
Updated: 2026-11-30
Summary: How to make factor graphs into anytime algorithms?
Status: Hidden
---

### How to make factor graphs into anytime algorithms?

- What about resumable, checkpointable [maybe already the case]?
    - Hypothesis: I think this would require externalizing the iteration logic to terminate for convergence or time and allow for storing the most recently fully-completed `Values`
- What about cache aware, cache oblivious? [this seems less straightforward]
- data oriented design patterns seem possibly helpful here? [https://www.dataorienteddesign.com/dodmain/node16.html](https://www.dataorienteddesign.com/dodmain/node16.html) or [https://www.dataorienteddesign.com/dodbook/](https://www.dataorienteddesign.com/dodbook/)
- What about constant memory? Sublinear memory usage? The sparsity of the graph/computation already helps here (so we’re somewhere less than quadratic in all the elements [fully connected graph] and then the bipartite structure helps reduce the constant factor any element only connects to “half” the graph at most)


Related Posts:

- [Factor Graphs and GTSAM - Review]({filename}/factor-graphs-and-gtsam-review.md)
