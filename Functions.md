The functionality provided in zonoLab is organized into five categories: properties, arithmetic, visualization, complexity, and auxiliary. The following provides a brief discussion of each function. More detailed information for using each function is available in the comments at the top of each file.

# Properties

* [Get leaves](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40hybZono/getLeaves.m) - ```getLeaves``` - returns all combinations of binary factors that result in non empty sets. Note: requires Gurobi.

# Arithmetic

* [Generalized intersection](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/and.m) - ```and``` or ```&``` - computes the generalized intersection of two sets with an optional third argument for a matrix.

* [Bounding box](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/boundingBox.m) - ```boundingBox``` - computes the axis-aligned bounding-box of a set and returns a zonotope with a diagonal generator matrix.

* [Cartesian product](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/cartProd.m) - ```cartProd``` - computes the Cartesian product of two sets.

* [Convex hull](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/convexHull.m) - ```convexHull``` - computes the convex hull of two sets. Note: currently, only available for zonotopes and constrained zonotopes. 

* [Halfspace intersection](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/halfspaceIntersection.m) - ```halfspaceIntersection``` - computes the intersection of a set with one or more halfspaces. Can also be used to compute the generalized halfspace intersection if a matrix is provided.

* [Linear mapping](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/mtimes.m) - ```mtimes``` or ```*``` - computes the linear mapping of a set by a matrix or scalar.

* [Minkowski sum](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/plus.m) - ```plus``` or ```+``` - computes the Minkowski sum of two sets.

* [Pontryagin difference](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/pontryDiff.m) - ```pontryDiff``` - computes the Pontryagin difference of two sets. Note: currently, the subtrahend must be a zonotope.

* [ReLU Neural Network]([Projection](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/projection.m)) - ```reluNN``` - computes the set-based mapping of a multi-layer ReLU-based neural network based on user-provided weights and biases assuming a bounded domain for each activation function.

* [One-step MLD reachable set](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/stepMLD.m) - ```stepMLD``` - computes the one-step reachable set of a Mixed-Logical-Dynamical (MLD) system.

* [Support function](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/supportFunc.m) - ```supportFunc``` - computes the value of the support function for a given set and one or more directions.

* [Union](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/union.m) - ```union``` - computes the union of two sets.

# Visualization

* [Plot](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/plot.m) - ```plot``` - plots a set with options to change the appearance of the set and to output the vertices and faces.

* [Projection](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/projection.m) - ```projection``` - projects a set onto a subset of dimensions provided as a vector of indicies. 

# Complexity

* Methods to produce an inner- or outer-approximation of a set or an exact copy of a set with reduced set representation complexity are currently under development.

# Auxiliary 

* [Match set type](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/matchSetType.m) - ```matchSetType``` - returns sets of the same type for two input sets of differing types.

* [Simplify set type](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/simplifySetType.m) - ```simplifySetType``` - returns the simpliest zonotopic set representation with zonotopes being more simple than constrained zonotopes and constrained zonotopes more simple than hybrid zonotopes.

 

<!--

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

<sup>1</sup> For ```zono``` and ```conZono``` objects only. 

<sup>2</sup> Set $\mathcal{Y}$ must be a ```zono``` object.

Note: Computational complexity assumes sets in $n$-dimensions and $n_g$ generators (where $n_g \leftarrow n_g + n_b$ for hybrid zonotopes) and matrix $R \in \mathbb{R}^{m \times n}$.

-->

