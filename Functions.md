This table is just an incomplete example and the entries are not correct.
# Arithmetic
| Operation | Mathematically | Method | Scalability | Limitations |
| ------------- |-------------| -------------| -------------|-------------|
Generalized intersection | $\mathcal{Z} \cap_R \mathcal{Y}$ | ```and``` or ```&``` | $\mathcal{O}(n_g)$ | - |
Cartesian product | $\mathcal{Z} \times \mathcal{Y}$ | ```cartProd``` | O(n) | - |
Intersection with halfspace(s) | $\mathcal{Z} \cap_R \lbrace x \mid H x \leq f \rbrace$ | ```halfspaceIntersection ``` | O(n) | - |
Linear mapping | $R \mathcal{Z} $ | ```mtimes ``` or ```*``` | O(n) | - |
Minkowski sum | $\mathcal{Z} \oplus \mathcal{Y}$  | ```plus``` or ```+``` | O(n) | - |
Projection onto subset of dimensions | $\Pi_d \mathcal{Z}$  | ```projection``` | O(n) | - |
One-step reach set for MLD system | $\mathcal{R}\_k \rightarrow \mathcal{R}\_{k+1} $  | ```stepMLD``` | O(n) | - |
Union | $\mathcal{Z} \cup \mathcal{Y} $ | ```union``` | O(n) | - |
Convex hull | $\text{CH}(\mathcal{Z} \cup \mathcal{Y}) $ | ```convexHull``` | O(n) | - |
Pontryagin difference | $\mathcal{Z} \ominus \mathcal{Y}$ | ```pontryaginDiff``` | O(n) | - |
Complement | $\mathcal{Z}^C $ | ```complement``` | O(n) | - |

<!--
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
-->

