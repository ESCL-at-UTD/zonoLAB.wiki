This tutorial provides an introduction to zonoLab including:
* creating zonotopes, constrained zonotopes, and hybrid zonotopes,
* performing set-based operations,
* visualizing sets in 2D and 3D, and
* advanced operations requiring optimization.

The following examples provide code, which you can copy and run in MATLAB, along with images of the corresponding outputs and/or plots.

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
Gb = [1 0;0 1];              % Binary generator matrix with 2 generators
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