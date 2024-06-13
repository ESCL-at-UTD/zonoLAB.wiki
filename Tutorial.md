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
      <th width="500px"> Resulting plot of hybrid zonotope </th>
    </tr>
  </thead>
  <tbody>
  <tr width="600px">
      <td>

```matlab
G = [1 0 1;0 1 1];  % Generator matrix with 3 generators
c = zeros(2,1);     % Center at the origin
Z = zono(G,c)       % Creates a zonotope
```
</td>
<td>

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Tutorial_zono_def.png)

</td>
</tr>
  </tbody>
</table>
