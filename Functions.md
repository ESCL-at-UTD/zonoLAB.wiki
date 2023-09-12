This table is just an incomplete example and the entries are not correct.
# Arithmetic
Option 1:
| Method        | Description  | hybZono        | conZono  | zono  |
| ------------- |-------------| :-------------:| :-------------:|:-------------:|
| and      | generalized intersection | O(n) | O(n) | O(n) |
| cartProd | Cartesian product | O(n) | O(n) | O(n) |
| halfspaceIntersection | intersection with $H x \leq f$ | O(n) | O(n) | O(n) |
| mtimes | linear mapping | O(n) | O(n) | O(n) |
| plus | Minkowski sum | O(n) | O(n) | O(n) |
| projection| projection onto specified dimensions | O(n) | O(n) | O(n) |
| stepMLD| 1-step reachable set for MLD system | O(n) | O(n) | O(n) |
| union| union of two sets | O(n) | O(n) | O(n) |
| convexHull| convex hull of two sets | O(n) | O(n) | O(n) |
| pontryaginDiff| Pontryagin difference of two sets | O(n) | O(n) | O(n) |
| complement| bounded complement of a set | O(n) | O(n) | O(n) |


Option 2:
| Operation | Mathematically | Method | Scalability | Limitations |
| ------------- |-------------| -------------| -------------|-------------|
Generalized intersection | $\mathcal{Z} \cap_R \mathcal{Y}$ | ```and``` | O(n) | - |
Cartesian product | $\mathcal{Z} \times \mathcal{Y}$ | ```cartProd``` | O(n) | - |
Intersection with halfspace(s) | $\mathcal{Z} \cap_R \left{x \mid H x \leq f\right}$ | ```halfspaceIntersection ``` | O(n) | - |

