---
Title: Integrate FormaK with GTSAM to generate factors, variables and factor graphs 
Category: Building
Tags: Fragment, Research, Factor Graph, FormaK 
Date: 2026-11-29
Updated: 2026-11-30
Summary: I could also do some [FormaK](https://github.com/buckbaskin/formak) integrations where a custom factor is generated that uses sympy and some *waves magic wand* to generate the custom factors for you. Then you can get an executor type pattern that assembles a FactorGraph for you as data comes in (e.g. unbounded, a fixed/constrained memory size, fixed/constrained factor size, fixed/constrained variable size, something dynamic based on compute time?)
Status: Hidden
---

### Idea: Integrate FormaK with GTSAM to generate factors, variables and factor graphs

I could also do some [FormaK](https://github.com/buckbaskin/formak)
integrations where a custom factor is generated that uses sympy and some *waves
magic wand* to generate the custom factors for you. Then you can get an
executor type pattern that assembles a FactorGraph for you as data comes in
(e.g. unbounded, a fixed/constrained memory size, fixed/constrained factor
size, fixed/constrained variable size, something dynamic based on compute
time?)


Related Posts:

- [Factor Graphs and GTSAM - Review]({filename}/factor-graphs-and-gtsam-review.md)
