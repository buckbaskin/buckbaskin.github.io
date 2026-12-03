---
Title: How to calculate gradient and variance w.r.t. lidar matching?
Category: Building
Tags: Fragment, Research, Optimization
Date: 2026-12-02
Updated: 2026-12-02
Summary: Hypothesis: sum of vector perpendicular to a plane in a point-to-plane matching struture
Status: Hidden
---

**Question:** How to calculate gradient and variance w.r.t. lidar matching?

Hypothesis: sum of vector perpendicular to a plane in a point-to-plane matching structure

**Idea:** point to plane registration distance for each point, then

- two metrics:
    - distance to plane (minimize this)
    - direction of plane surface (maybe characterize as plane normals)
- Estimate variance / quality by matching minimized distance along the normal, calculate variance as variability distances along each axis
- Observe variability directions as normals, it feels like there’s some operation to identify if there are directions that aren’t well constrained (low condition number? low rank?) on certain axis to indicate high variability.
- If you drive down a straight corridor and can’t see the end, then you have no info about how far along you are, but should have nice matches.

- [ ] I think there’s a paper to find about point to plane lidar registration
    - [ ] maybe [https://arxiv.org/pdf/2305.00287](https://arxiv.org/pdf/2305.00287) “An Efficient Plane Extraction Approach for Bundle Adjustment on LiDAR Point clouds”
    - [ ] maybe it’s a scaramuzza paper I’m thinking of? less likely

**Aside:** planes are nice because you can fit them out of the critical path in a mapping process, then you just take individual points from the new input scans


Related Posts:

- [Handling Constrained Optimization in Factor Graphs for Autonomous Navigation - Review]({filename}/handling-constrained-optimization-in-factor-graphs-for-autonomous-navigation-review.md)
