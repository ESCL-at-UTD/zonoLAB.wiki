This tutorial provides an introduction to zonoLab including:
* creating zonotopes, constrained zonotopes, and hybrid zonotopes,
* performing set-based operations,
* visualizing sets in 2D and 3D, and
* advanced operations requiring optimization.

The following examples provide code, which you can copy and run in MATLAB, along with images of the corresponding outputs and/or plots. Code for these examples is also provided in [Tutorial.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/Tutorial.m).

# Creating Sets

Sets of the [hybZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40hybZono), [conZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40conZono), and [zono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40zono) classes can be created multiple ways, which are all described in more detail in the comments provided at the top of each class definition file. Here are some examples of how to define a zonotope, constrained zonotope, and hybrid zonotope.

<table>
  <thead>
    <tr>
      <th width="500px"> MATLAB code </th>
      <th width="500px"> Resulting output </th>
    </tr>
  </thead>
  <tbody>
  <tr width="600px">
      <td>

Creating a zonotope:

```matlab
G = [1 0 1;0 1 1];  % Generator matrix with 3 generators
c = zeros(2,1);     % Center at the origin
Z = zono(G,c)       % Creates a zonotope
```
</td>
<td>

![zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_zono_def.png)

</td>
</tr>
<tr>
<td>

Creating a constrained zonotope:

```matlab
G = [1 0 1;0 1 1];   % Generator matrix with 3 generators
c = zeros(2,1);      % Center at the origin
A = ones(1,3);       % Constraint matrix with 1 constraint
b = 1;               % Constraint offset vector
C = conZono(G,c,A,b) % Creates a constrained zonotope
```

</td>
<td>

![constrained zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_conzono_def.png)

</td>
</tr>
<tr>
<td>

Creating a hybrid zonotope:

```matlab
Gc = [1 0 1;0 1 1];          % Continuous generator matrix with 3 generators
Gb = [1 2;2 1];              % Binary generator matrix with 2 generators
c = zeros(2,1);              % Center at the origin
Ac = ones(1,3);              % Continuous constraint matrix with 1 constraint
Ab = ones(1,2);              % Binary constraint matrix with 1 constraint
b = 1;                       % Constraint offset vector
H = hybZono(Gc,Gb,c,Ac,Ab,b) % Creates a hybrid zonotope
```

</td>
<td>

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_hybzono_def.png)

</td>
</tr>
  </tbody>
</table>

Note that ```nGc``` and ```nGb``` properties denote the number of continuous and binary factors for the [hybZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40hybZono) class corresponding to the continuous and binary generator and constraint matrices, ```Gc```, ```Gb```, ```Ac```, and ```Ab```.  Alternatively, for the [conZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40conZono) class, ```nG``` is used to denote the number of (continuous) factors corresponding to the generator and constraint matrices ```G``` and ```A```.

# Set Operations

The [abstractZono](https://github.com/ESCL-at-UTD/zonoLAB/tree/main/%40abstractZono) class is an abstract superclass for [hybZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40hybZono), [conZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40conZono), and [zono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40zono) that enables many operations to be performed regardless of the type of zonotopic set. For more information, please see the [complete list of functions](https://github.com/ESCL-at-UTD/zonoLab/wiki/Functions). Here are some examples of how to compute linear mappings, Minkowski sums, and generalized intersections based on the sets defined above.

<table>
  <thead>
    <tr>
      <th width="500px"> MATLAB code </th>
      <th width="500px"> Resulting output </th>
    </tr>
  </thead>
  <tbody>
  <tr width="600px">
      <td>

Linear mapping of a zonotope from 2D to 3D using overloaded ```*``` (```mtimes```) operator:

```matlab
M = [1 0;0 1;1 1];  % 3x2 matrix
Zm = M*Z            % Linear mapping
```
</td>
<td>

![mtimes](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_mtimes.png)

</td>
</tr>
<tr>
<td>

Minkowski sum of a zonotope and constrained zonotope using overloaded ```+``` (```plus```) operator:

```matlab
ZC = Z + C   % Minkowski sum
```

</td>
<td>

![plus](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_plus.png)

</td>
</tr>
<tr>
<td>

Intersection of a hybrid zonotope and a constrained zonotope using the overloaded ```&``` (```and```) operator:

```matlab
HC = H & C   % Intersection
```

</td>
<td>

![and](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_and.png)

</td>
</tr>
  </tbody>
</table>

# Plotting

Plotting in 2D and 3D for [hybZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40hybZono), [conZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40conZono), and [zono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40zono) objects is based on identifying the vertices and faces needed to use the ```patch``` function in MATLAB. Here are two examples of how to plot sets.

<table>
  <thead>
    <tr>
      <th width="500px"> MATLAB code </th>
      <th width="500px"> Resulting output </th>
    </tr>
  </thead>
  <tbody>
  <tr width="600px">
      <td>

Plot a random zonotope in 3D as transparent blue and output vertex and face information:

```matlab
seed = 2;
n = 3;
nG = 3;
Zr = randomSet(seed,'zono',n,nG);
figure;
[v,f] = plot(Zr,'b',0.1)
```
</td>
<td>

![mtimes](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_plotting_zono.png)

</td>
</tr>
<tr>
<td>

Plot a hybrid zonotope with custom options:

```matlab
optsPlot = plotOptions;
optsPlot.FaceColor = 'r';
optsPlot.FaceAlpha = 0.5;
optsPlot.LineWidth = 3;
figure; 
plot(H,optsPlot)
```

</td>
<td>

![plus](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_plot_hybzono.png)

</td>
</tr>
  </tbody>
</table>

Note that the output ```v``` contains the vertices of the set where each row corresponds to a vertex and each column corresponds to a dimension. Currently, there is no effort to identify and remove duplicate vertices so some points may be repeated (like in the example above). The output ```f``` contains the faces of the set where the indices stored in i<sup>th</sup> row of ```f``` denote the rows of the  ```v``` matrix for each vertex in the i<sup>th</sup> face. For [hybZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40hybZono) and [conZono](https://github.com/ESCL-at-UTD/zonoLab/tree/main/%40conZono) objects, different faces may contain different numbers of vertices, in which case the rows of ```f``` are padded with ```NaN```.