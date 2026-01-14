# Wireless Network Planning (Base Station Placement + User Assignment)

## Sets and indices
- Users:  $\mathcal{U}=\{1,\dots,N\}$
- Candidate sites (base stations): $\mathcal{B}=\{1,\dots,M\}$
- Indices: $u \in \mathcal{U}$, $b \in \mathcal{B}$

## Parameters (given data)
- User $u$ location: $(x_u, y_u)$
- Candidate site $b$ location: $(X_b, Y_b)$
- Fixed installation cost at site $b$: $f_b \ge 0$
- Serving cost from site $b$ to user $u$: $c_{ub} \ge 0$

The serving cost is the Euclidean distance:
$
c_{ub} = d_{ub} = \sqrt{(x_u - X_b)^2 + (y_u - Y_b)^2}.
$

## Decision variables
- Installation decision:
  $
  x_b \in \{0,1\}, \quad \forall b \in \mathcal{B}
  $
  where $x_b = 1$ means a base station is installed at candidate site $b$.

- Assignment decision:
  $
  z_{ub} \in \{0,1\}, \quad \forall u \in \mathcal{U}, \forall b \in \mathcal{B}
  $
  where $z_{ub} = 1$ means user $u$ is served by base station $b$.

---

## Optimization problem (ILP / Facility Location Formulation)

$$
\begin{aligned}
\min_{\{x_b,z_{ub}\}} \quad
& \underbrace{\sum_{u\in\mathcal{U}}\sum_{b\in\mathcal{B}} c_{ub}\, z_{ub}}_{\text{total serving cost}}
\;+\;
\underbrace{\sum_{b\in\mathcal{B}} f_b\, x_b}_{\text{total installation cost}}
\\[6pt]
\text{s.t.}\quad
& \sum_{b\in\mathcal{B}} z_{ub} = 1, 
&& \forall u\in\mathcal{U}
\qquad\text{(each user is assigned to exactly one BS)}
\\[6pt]
& z_{ub} \le x_b,
&& \forall u\in\mathcal{U},\ \forall b\in\mathcal{B}
\qquad\text{(assignment implies installation)}
\\[6pt]
& x_b \in \{0,1\},
&& \forall b\in\mathcal{B}
\\[2pt]
& z_{ub} \in \{0,1\},
&& \forall u\in\mathcal{U},\ \forall b\in\mathcal{B}.
\end{aligned}
$$

---

## Explanation

### Objective
- **Serving cost**: $\sum_{u,b} c_{ub} z_{ub}$ adds the cost from each user to the base station that serves them.
  - If $c_{ub}=d_{ub}$, this means "minimize the total distance from users to their assigned sites."
- **Installation cost**: $\sum_b f_b x_b$ adds the fixed cost for every site where a base station is installed.

### Constraints
1. **Unique service for each user**
   $
   \sum_{b} z_{ub} = 1
   $
   Each user must be served by exactly one base station.

2. **You can only connect to an installed base station**
   $
   z_{ub} \le x_b
   $
   If $z_{ub}=1$ (user $u$ is assigned to $b$), then necessarily $x_b=1$ (site $b$ is installed).
   This encodes the logical implication:
   $
   z_{ub}=1 \Rightarrow x_b=1.
   $

### Problem class
This is a **0–1 Integer Linear Program** (ILP), commonly known as the **uncapacitated facility location** or **base station placement** problem.
