---
Title: Handling Constrained Optimization in Factor Graphs for Autonomous Navigation - Review
Category: Building
Tags: Research, Factor Graph
Date: 2026-12-02
Updated: 2026-12-02
Summary: Reviewing [Handling Constrained Optimization in Factor Graphs for Autonomous Navigation](http://arxiv.org/abs/2208.06325) to better understand methods for constrained optimization with factor graphs.
---

Reviewing [Handling Constrained Optimization in Factor Graphs for Autonomous
Navigation](http://arxiv.org/abs/2208.06325) to better understand methods for
constrained optimization with factor graphs.

> In this paper, we model constraints over variables within factor graphs by
> introducing a factor graph version of the method of Lagrange Multipliers. We
> show the potential of our method by presenting a full navigation stack based
> on factor graphs. Differently from standard navigation stacks, we can model
> both optimal control for local planning and localization with factor graphs,
> and solve the two problems using the standard ILS methodology.

Learning goal: how to include constraints in factor graphs

Related Papers:

- [Factor Graphs and GTSAM - Review]({filename}/factor-graphs-and-gtsam-review.md)
- [https://en.wikipedia.org/wiki/Lagrange_multiplier](https://en.wikipedia.org/wiki/Lagrange_multiplier)

Citations that are interesting:

- [ICS Incremental Constrained Smoothing for State Estimation](ttk), better state estimation via inequality constraints
- [A factor graph approach to estimation and model predictive control on unmanned aerial vehicles.](ttkTODO). Sequential Quadratic Programming approach to factor graphs
- [Equality constrained linear optimal control with factor graphs](https://arxiv.org/pdf/2011.01360). Interested in it for the special-case? constraint solver
- [A factor-graph approach for optimization problems with dynamics constraints.](https://arxiv.org/abs/2011.06194) I'm interested in this paper for it's description of the barrier method for maintaining constraints and relations to the Interior-Point Method

## Section 1: Introduction

> The aim of this paper is to present a unified formulation for estimation and
> control problems. This unification can be very convenient as estimation and
> control could consistently share common information such as system dynamics,
> external disturbances, and uncertainty models.

> Our system models the localization problem as scan matching with implicit
> data association where the likelihood of the current estimate is evaluated
> through the distance between the scan and the map.

Say more?

> ... we introduce constraint factors and obstacle avoidance factors: the
> latter ones model the minimization of an artificial potential function

Lagrange multiplier:

- existing function + modifier function
- modifier function derivative is 0 / minima when the constraint is satisfied, increasing when not
- local minima solution exists when existing function derivative is 0, then modifier function minima exists when modifier derivative is zero
- combined minima occurs when both derivatives are zero

> We validated our approach by running our system both in simulation and on a
> custom-made robot, where all software runs on a Raspberry PI 4.

> We compare our system with the well-known ROS navigation stack, combining
> `amcl` for localization and the `teb_local_planner2`, the Timed Elastic Band
> [21] ROS plugin of move_base3, for local planning.

> Finally, experimental results confirm that when approaching constrained
> optimization problems on the models we analyzed, our generic solver
> outperforms a state-of-the-art nonlinear programming solver such as IPOPT in
> runtime while producing comparable trajectories and final cost value.

Algorithm References:

- localization via ROS AMCL
    - w/ sim / ground truth
        - run time
        - distance to ground truth
    - w/o ground truth
        - run time
        - similarity to AMCL
- local planning via ROS teb_lobal_planner2
    - run time
    - integral distance of trajectories
- optimization: IPOPT
    - run time
    - final error

## Section 2: Related Work

Paper to scan:

- [ICS Incremental Constrained Smoothing for State Estimation](ttkTODO), better state estimation via inequality constraints

> Mukadam et al. et al. [18] were the first to optimize a unique factor graph
> for both trajectory estimation and motion planning, where trajectories are
> modeled using continuous Gaussian Processes [11]. However, they were only
> relying on soft constraints.

**Q**: How do we achieve hard constraints with this method?

- **A**: Lagragian Multipliers and multi-step optimization

> Later on, the problem of addressing constrained optimization received
> increasing attention, starting from Ta et al. [26]. They present a factor
> graph version of Sequential Quadratic Programming (SQP) to handle nonlinear
> equality constraints and apply their approach to the development of an MPC
> framework on unmanned aerial vehicles.
> 
> Our work can be viewed as an extension of this method, where we model both
> equality and inequality constraints using factor graphs. In place of SQP, we
> rely on the Method of Lagrange Multipliers because, differently from SQP, no
> quadratic programming solver is required for the internal iterations when
> addressing inequalities.


Paper to Scan:

- [26] Duy-Nguyen Ta, Marin Kobilarov, and Frank Dellaert. [A factor graph approach to estimation and model predictive control on unmanned aerial vehicles.](ttkTODO). Sequential Quadratic Programming approach to factor graphs


> Yang et al. [29] include control inputs in a factor graph to solve a Linear
> Quadratic Regulator problem subject to auxiliary equality constraints. During
> the variable elimination process, when constrained variables are eliminated,
> a specialized solver is used for solving the constrained sub-problem
> separately. Differently from them, our method can handle both equality and
> inequality constraints and does not require a specialized solver, as it uses
> a standard ILS algorithm.

Paper to Scan:

- [29] Shuo Yang, Gerry Chen, Yetong Zhang, Howie Choset, and Frank Dellaert. [Equality constrained linear optimal control with factor graphs](https://arxiv.org/pdf/2011.01360). In 2021 IEEE International Conference on Robotics and Automation (ICRA), pages 9717–9723, 2021.

[Solver to Find Equivalent Faster Factor Graphs](blog/solver-to-find-equivalent-faster-factor-graphs.html){: .card }

> To the best of our knowledge, only Xie et al. [28] introduce both equality
> and inequality constraints in factor graphs. In particular, they present a
> factor graph version of a barrier based approach to constrained optimization
> similar to the well known Interior-Point Method. Our work can be viewed as
> complementary to Xie et al., in that we present an implementation of the
> Method of Lagrange Multipliers, as an alternative to the Interior-Point
> Method.

Paper to Scan:

- [28] Mandy Xie, Alejandro Escontrela, and Frank Dellaert. [A factor-graph approach for optimization problems with dynamics constraints.](https://arxiv.org/abs/2011.06194) CoRR, abs/2011.06194, 2020. I'm interested in this paper for it's description of the barrier method and relations to the Interior-Point Method

> Sodhi et. al [25] proposes an approach to refine the estimate of past trajectories: to accomplish collision-free trajectories, states are subject to inequality constraints. To the best of our knowledge they have been the first to introduce the Method of Lagrange Multipliers in the context of incremental smoothing.

## Section 3: Factor Graph Optimization

...

## Section 4: Localization as Registration on a Distance Matrix

[How to calculate gradient and variance w.r.t. lidar matching](/blog/how-to-calculate-gradient-and-variance-wrt-lidar-matching.html){: .card}

Factor structure: distance to nearest obstacle on the map, minimize this,
calculate jacobian numerically. Claim is "fast runtime with high accuracy and
ease of implementation"

**Q**: Do they follow up with these claims?

- [x] fast runtime
- [x] high accuracy [on an existing map?]
- [ ] ease of implementation

## Section 5: MPC With Obstacle Avoidance for Unicycle

MPC structures:

- motion model factor as deviation from kinematic motion model in state space
- cost deviation from reference state, reference command
- cost distance to obstacles, 0 at safe distance, max at collision distance [needs some sort of decision about signed obstacle desired relative side], plus a clockwise/counterclockwise gradient to move the optimization around local minima

 

You can cost control magnitudes, state magnitudes as costs, but need a
different method if you want to bound the control to be within actuation
limits. Solution: apply less-equal/inequality constraints to control variables.
Probably could also do this for speed (e.g. no reversing when in forward gear)

Two new concepts enable equality, inequality constraints:

- constraint factors
- constraint variables

## Section 6: Extending Iterative Least Squares Solvers for Constrained Optimization

Note: they apply the constraint variables update separately from the Lagrange
Multiplier factors separately. It’s not fully clear why. Maybe you keep each
separate so you’re updating in a "linear" regime one variable at a time. I
guess iterative least squares somewhat assumes a linear system, although they
also mention a linearization step.

It seems intuitively to me like we could set this up with something a little
more straightforward than my understanding of their method, but maybe I’m also
not fully understanding the complexity of actually condensing the idea to the
implementation.

- Maybe the resolution is to try and implement a v_max and w_max constraint to a factor graph like they describe

[Project Idea: Prototype Constrained Optimization with Factor Graph](blog/project-idea-prototype-constrained-optimization-with-factor-graph.html){: .card }

## Section 7 Experiments

Experiment setup description

> We tested our system both in simulation and on a real custom made unicycle
> robot4 equipped with a 2D lidar (InnoMaker-LD06), running on a Raspberry PI4
> board at our Department, whose map is shown in Fig. 4. Comparative
> experiments have been conducted in simulation with a similar robot
> configuration, on a laptop Intel(R) Core(TM) i7-10750H CPU running at 2.60GHz
> with 16GB of RAM. We evaluate separately our factor graph-based localization
> (Sec. VII-A) and our MPC controller (Sec. VII-C). For a better understanding
> of the behavior of MPC optimization, we report the internals of an MPC
> iteration in Sec. VII-B. In all simulations, we set velocity limits to |v| <
> 1 m/s and |ω| < 1 rad/s.

### Section 7a Localization

Simulation: ROS stage environment, then run AMCL [baseline/control] and their
algorithm against data generated there.

Notes on implementation variance:

- distances less than map resolution down-weighted
- distances ≥ 0.3m discarded to disregard the effects of unexpected obstacles [this seems questionable? in simulations all objects are expected?]
- Lidar returns > 10m dropped as "out of range" to focus on local navigation

### Section 7b Maneuvers through MPC

Examples shown demonstrate adherence to limits, but it’s also not clear to me
that the examples shown would demonstrate adherence even if there were no
limits logic added

### Section 7c MPC based navigation

> Our approach safely drove the robot during the whole 12 hours of simulation
> producing highly repeatable results that are summarized Tab. I.

**Q**: Is this 12 hours of simulated time? What do they mean with "highly repeatable
results"?

- **A**: It seems like they ran the global planner across different goal points, then reran the optimizer (theirs and baseline) then computed distances and variance in results. The repeatable claim is that the maximum variance seems similar or less than the maximum variance of the ROS stack. It seems like it’d be helpful to say that in comparing across N paths the variance was less in X of N cases.
- DIAG is [I’m guessing] the department map

> For each path we store the ground truth poses published by ROS stage and the
> duration in seconds. The path length is computed by summing the distance
> between subsequent ground truth poses.

Comparing path arc lengths and duration to reach goals seems incomplete? It seems like you
could compare more complete measures of distances between paths?

> On long paths, where narrow passages account only for a small portion of the
> whole path, ROS duration is on average 95% of ours, while on paths mostly
> consisting of narrow passages ROS duration is 81% of ours. We can infer that
> the difference in path duration is due to our approach begin more
> conservative in narrow passages.
 
- The note on relative duration is sort of helpful that the approach is more conservative. Consider if you normalize for average speed, then you could see if the algorithm was adding more twists and turns too?
- Overall, it comes across as finding the listing of statistics that are better. I get that the goal is to show

**Q:** it does occur to me that they don’t show the baseline without the
constraints? e.g. that the ROS solution violates the constraints or that their
MPC solution without constraints would violate constraints or would cause
collisions, etc.

- I’d be interested in it for comparison, for runtime, for results produced, etc.

IPOPT, set to nonlinear mode

> Four different goals were considered starting from a given initial pose,
> resulting in both forward and backward trajectories. Tab. III shows the
> results obtained, while Fig. 8 plots control inputs optimized with the two
> methods corresponding to the last row of Tab. III.

> As a termination criterion for our solver, we consider the norm of the
> perturbation vector and that of the constraint violations. Optimization is
> stopped when: ||∆x||2 < x, ||Cx + c||∞ < c, ||max(Dx + d, 0 ̄)||∞ < d, where
>  ̄0 is the vector of all zeros, and x, c, d = 1e−4.

Our solver is around 2 orders of magnitude faster than IPOPT at converging.

**Q:** What is the termination for IPOPT? How sensitive are their results to
the termination condition (e.g. if they terminate late or terminate just early
enough to get within epsilon of the IPOPT errors or most terminations would be
successful)

- Terminal with all conditions seems to be less likely to be sensitive, because it’s the condition that the states have started stabilizing, costs are stabilizing, constraints are satisfied
- You could make a "pareto front" of error w.r.t. IPOPT vs iteration count and time

> Two aspects make this possible. The first is the Method of Lagrange
> Multipliers, whose iterations are more compact than those of Interior-Point.
> The second is that factor graph optimization is highly efficient for sparse
> optimization problems, such as the one we are solving.

I’d be interested to see these points proved out, running factor graph only
without lagrange and compute time, then method of lagrange multipliers
tick-tock/primal-dual multi-iteration added in.

Individual iterations are faster (maybe it’s one side of a dual that’s
counted?) and there are fewer iterations

**Q:** Does IPOPT have setup parameters? Are the results sensitive to IPOPT
setup?

> Moreover, experiments conducted with IPOPT confirm that our solver gives the
> advantage of both an improvement in computational time and a unified
> formulation for estimation and control problems.

I generally agree with the compute time note, but it’s not clear to me that you
couldn’t also solve these problems with IPOPT.

# Conclusion

## Open Questions


**Q**: How to calculate gradient and variance w.r.t. lidar matching?

It seemed like they didn't follow up on their ease of implementation point, or
at least it didn't stand out to me the same way that their runtime or path
metrics did. Perhaps because it lacks a clear base or reference for what's easy
vs hard.

**Q:** it does occur to me that they don’t show the baseline without the
constraints? e.g. that the ROS solution violates the constraints or that their
MPC solution without constraints would violate constraints or would cause
collisions, etc.

**Q**: What is the termination for IPOPT? How sensitive are their results to
the termination condition (e.g. if they terminate late or terminate just early
enough to get within epsilon of the IPOPT errors or most terminations would be
successful)

**Q**: Does IPOPT have setup parameters? Are the results sensitive to IPOPT
setup?
