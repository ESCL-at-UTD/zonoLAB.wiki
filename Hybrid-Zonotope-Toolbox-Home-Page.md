This is a work in progress. Please check back in September 2023 for a more complete version.

# Introduction

The Hybrid Zonotope Toolbox is a MATLAB-based software package for generating, manipulating, and analyzing _hybrid zonotopes_, a set representation that is equivalent to the union of $2^N$ constrained zonotopes (i.e. convex polytopes). Hybrid zonotopes are represented in _Hybrid Constrained Generator-representation_ (HCG-rep), with the shorthand notation $\mathcal{Z}_h = \langle G^c,G^b,c,A^c,A^b,b\rangle\subset\mathbb{R}^n$, such that 

$$\mathcal{Z}_h = \lbrace z = \left[G^c \ G^b\right] \begin{bmatrix}\xi^c \atop\xi^b \end{bmatrix}  + c \ | \ \begin{bmatrix}\xi^c \atop\xi^b \end{bmatrix} \in \mathcal{B}\_{\infty}^{n\_{g}} \times \lbrace -1,1\rbrace^{n\_{b}}, \ \left[A^c \ A^b\right] \begin{bmatrix}\xi^c \atop\xi^b \end{bmatrix}  = b \rbrace, $$

where:   
* $n$ denotes the dimension of the space,
* $n\_g$ denotes the number of continuous generators forming the columns of $G^c \in \mathbb{R}^{n \times n\_g}$, which are multiplied by the $n\_g$ factors $\xi^c \in \mathbb{R}^{n\_g}$,
* $n\_b$ denotes the number of binary generators forming the columns of $G^b \in \mathbb{R}^{n \times n\_b}$, which are multiplied by the $n\_b$ factors $\xi^b \in \mathbb{R}^{n\_b}$,
* $n\_c$ denotes the number of linear equality constraints,
* $c\in\mathbb{R}^n$ is the center,
* $\mathcal{B}\_{\infty}^{n\_{g}}$ is the $n\_g$-dimensional unit hypercube such that $\mathcal{B}\_{\infty}^{n\_{g}} = \lbrace x \in \mathbb{R}^{n} \ | \ \|| x \||\_\infty \leq 1 \rbrace$,
* $\lbrace -1,1\rbrace^{n\_{b}}$ is the set of all $n\_{b}$-dimensional binary vectors (i.e. vertices of $\mathcal{B}\_{\infty}^{n\_{b}}$),
* $A\_c \in \mathbb{R}^{n\_c \times n\_g}$ is the continuous factor constraint coefficient matrix,
* $A\_b \in \mathbb{R}^{n\_c \times n\_b}$ is the binary factor constraint coefficient  matrix, and 
* $b \in \mathbb{R}^{n\_c}$ is the constraint offset vector.

In this toolbox, hybrid zonotopes are represented using the class [hybZono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40hybZono). Constrained zonotopes and zonotopes can be viewed as specific cases of hybrid zonotopes and are also represented using the classes [conZono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40conZono) and [zono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40zono), respectively. All three classes inherit properties from the abstract superclass [abstractZono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40abstractZono), which contains the properties and methods commonly used by [hybZono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40hybZono), [conZono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40conZono), and [zono](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/tree/main/%40zono).


# Background 
<!--
%%% Need to decide on a license agreement and the details.
The Hybrid Zonotope Toolbox is open source. You are free to use it for personal, academic, or commercial purposes. You can modify t
-->

# Getting Started
The Hybrid Zonotope Toolbox does not require installation beyond [adding the folder and subfolders to the path in MATLAB](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).

# Cite

Please cite the following publication if you publish work based on the Hybrid Zonotope Toolbox:

* Trevor J. Bird, Herschel C. Pangborn, Neera Jain, Justin P. Koeln, [Hybrid zonotopes: A new set representation for reachability analysis of mixed logical dynamical systems](https://www.sciencedirect.com/science/article/pii/S0005109823002674), Automatica, Volume 154, 2023. ([preprint with full proofs](https://arxiv.org/pdf/2106.14831.pdf))


<!--
c + G_c \xi_c + G_b \xi_b \ | \ A_c \xi_c + A_b \xi_b = b, \ \|| \xi_c \||_\infty \leq 1, \xi_b \in \lbrace -1, 1 \rbrace^{n\_{g,b}} \rbrace $$
-->

<!--
[[https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/blob/main/figure_conZono.png]]
-->

<!--
```matlab
rng(3) % 2 was the working example
nG = 40; % 5 was the working example
nC = 15; % 1 was the working example
G = 2*rand(3,nG)-1;
c = zeros(3,1);
A = 2*rand(nC,nG)-1;
b = 2*rand(nC,1)-1;
obj = conZono(G,c,A,b);
```
-->

# License

The Hybrid Zonotope Toolbox is distributed under the [GNU General Public License (GPL)](https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox/blob/main/LICENSE). The paper provided above must be referenced when the Hybrid Zonotope Toolbox is used in published work. This Toolbox is distributed without any warranty and, therefore, the user is responsible for assessing the correctness of the software.
