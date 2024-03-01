This table is just an incomplete example and the entries are not correct.
# Arithmetic
| Operation | Mathematically | Method | Scalability |
| ------------- |-------------| -------------| -------------|
Generalized intersection | $\mathcal{Z} \cap_R \mathcal{Y}$ | ```and``` or ```&``` | $\mathcal{O}(m n n_g)$ |
Cartesian product | $\mathcal{Z} \times \mathcal{Y}$ | ```cartProd``` | $\mathcal{O}(1)$ |
Convex hull<sup>1</sup> | $\text{CH}(\mathcal{Z} \cup \mathcal{Y}) $ | ```convexHull``` | $\mathcal{O}(n_g)$  |
Intersection with halfspace(s) | $\mathcal{Z} \cap_R \lbrace x \mid H x \leq f \rbrace$ | ```halfspaceIntersection ``` | $\mathcal{O}(n_H m n n_g)$ |
Linear mapping | $R \mathcal{Z} $ | ```mtimes ``` or ```*``` | $\mathcal{O}(m n n_g)$ | 
Minkowski sum | $\mathcal{Z} \oplus \mathcal{Y}$  | ```plus``` or ```+``` |  $\mathcal{O}(n)$  |
Pontryagin difference<sup>2</sup> | $\mathcal{Z} \ominus \mathcal{Y}$ | ```pontryDiff``` | $\mathcal{O}(2^{n_g} n^2 n_g$ |
Projection onto subset of dimensions | $\Pi_d \mathcal{Z}$  | ```projection``` | $\mathcal{O}(1)$ |
One-step reach set for MLD system | $\mathcal{R}\_k \rightarrow \mathcal{R}\_{k+1} $  | ```stepMLD``` | $\mathcal{O}(n^3_g)$ |
Union | $\mathcal{Z} \cup \mathcal{Y} $ | ```union``` | $\mathcal{O}(n_g)$ |
<!--
Complement | $\mathcal{Z}^C $ | ```complement``` | O(?) |
-->

<sup>1</sup> For ```zono``` and ```conZono``` objects only. 

<sup>2</sup> Set $\mathcal{Y}$ must be a ```zono``` object.

Note: Computational complexity assumes sets in $n$-dimensions and $n_g$ generators (where $n_g \leftarrow n_g + n_b$ for hybrid zonotopes) and matrix $R \in \mathbb{R}^{m \times n}$.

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

