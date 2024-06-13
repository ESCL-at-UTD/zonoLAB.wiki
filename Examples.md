# Neural Networks

The [exampleReluNN.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/Neural_Networks/exampleReluNN.m) example demonstrates how a trained ReLu Neural Network (NN) can be represented as a hybrid zonotope. Given the weights and biases for a NN trained to approximate the function $f(x_1,x_2) = cos(x_1) + sin(x_2)$, a hybrid zonotope is created using [reluNN](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/reluNN.m). Since this NN has 2 inputs and 1 output, the resulting hybrid zonotope has 3 dimensions, with the first two corresponding to the inputs and the third corresponding to the output. In addition to these 2 inputs and 1 output, there are 3 hidden layers with widths of 20, 10, and 10 neurons. This results in a total of 40 neurons, which corresponds to the number of binary factors in the resulting hybrid zonotope. This zonotope also has 162 continuous factors and 120 constraints. Of the 2<sup>40</sup> $\approx$ 10<sup>12</sup> possible combinations of these 40 binary factors, only 980 of these combinations result in a non-empty set (which can be computed using the [getLeaves](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40hybZono/getLeaves.m) function.

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_NN.png)

# Model Predictive Control

<table>
  <tbody>
  <tr>
      <td width="800px"> 

The [exampleDoubleIntegrator.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/MPC/exampleDoubleIntegrator.m) example demonstrates how the explicit feedback control policy for Model Predictive Control (MPC) can be represented as a hybrid zonotope. For a double-integrator system with 2 states, 1 input, state and input constraints, LQR-based terminal constraint, and a prediction horizon of 5 steps, the resulting hybrid zonotope has 80 continuous factors, 18 binary factors, and 60 constraints. A key step in generating this hybrid zonotope is determining bounds on the dual variables of the MPC optimization problem. Computing these bounds is computationally expensive and is a limiting factor in the scalability of this approach. If estimates of these bounds are known, these estimates can be provided to avoid this computational expense. However, if the provided bounds are too small, the resulting hybrid zonotope may not accurately reflect the feasible domain of the original MPC problem. Once these bounds are known, the construction of the hybrid zonotope is performed in [mpQPMap](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/globalFunctions/mpQPMap.m) using purely algebraic methods including Cartesian productions, halfspace intersections, and projections. 
</td>
<td width="400px">

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_MPC.png)

</td>
</tr>
  </tbody>
</table>


# MLD Reachability

# Nonlinear Reachability