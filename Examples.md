# Neural Networks

The [exampleReluNN.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/Neural_Networks/exampleReluNN.m) example demonstrates how a trained ReLu Neural Network (NN) can be represented as a hybrid zonotope. Given the weights and biases for a NN trained to approximate the function $f(x_1,x_2) = cos(x_1) + sin(x_2)$, a hybrid zonotope is created using [reluNN](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/reluNN.m). Since this NN has 2 inputs and 1 output, the resulting hybrid zonotope has 3 dimensions, with the first two corresponding to the inputs and the third corresponding to the output. In addition to these 2 inputs and 1 output, there are 3 hidden layers with widths of 20, 10, and 10 neurons. This results in a total of 40 neurons, which corresponds to the number of binary factors in the resulting hybrid zonotope. This zonotope also has 162 continuous factors and 120 constraints. Of the 2<sup>40</sup> $\approx$ 10<sup>12</sup> possible combinations of these 40 binary factors, only 980 of these combinations result in a non-empty set (which can be computed using the [getLeaves](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40hybZono/getLeaves.m) function.

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_NN.png)

# Model Predictive Control

<table>
  <tbody>
  <tr>
      <td width="600px"> 

The [exampleDoubleIntegrator.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/MPC/exampleDoubleIntegrator.m) example demonstrates how the explicit feedback control policy for Model Predictive Control (MPC) can be represented as a hybrid zonotope. For a double-integrator system with 2 states, 1 input, state and input constraints, LQR-based terminal constraint, and a prediction horizon of 5 steps, the resulting hybrid zonotope has 80 continuous factors, 18 binary factors, and 60 constraints. A key step in generating this hybrid zonotope is determining bounds on the dual variables of the MPC optimization problem. Computing these bounds is computationally expensive and is a limiting factor in the scalability of this approach. If estimates of these bounds are known, these estimates can be provided to avoid this computational expense. However, if the provided bounds are too small, the resulting hybrid zonotope may not accurately reflect the feasible domain of the original MPC problem. Once these bounds are known, the construction of the hybrid zonotope is performed in [mpQPMap](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/globalFunctions/mpQPMap.m) using purely algebraic methods including Cartesian productions, halfspace intersections, and projections. 
</td>
<td width="400px">

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_MPC.png)

</td>
</tr>
  </tbody>
</table>


# Hybrid System Reachability

<table>
  <tbody>
  <tr>
      <td width="600px"> 

The [exampleTwoEquilibrium.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/MLD_Reachability/exampleTwoEquilibrium.m) example demonstrates how hybrid zonotopes can be used to compute the reachable sets for a discrete-time Piece-Wise Affine (PWA) system using two different approaches. The first approach converts the PWA system into a Mixed Logical Dynamical (MLD) system (using [HYSDEL](https://www.uiam.sk/~kvasnica/hysdel3/)) and then uses the [stepMLD](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/%40abstractZono/stepMLD.m) function to compute the reachable sets. The second approach uses the notion of state-update sets, where the PWA dynamics mapping the states at time step $k$ to time step $k+1$ are represented as a hybrid zonotope, which is then used to forward propagate the reachable sets. While both approaches have merits, with application-dependent tradeoffs, the PWA approach is more direct, and does not require using HYSDEL, but results in a set-representation complexity that is slightly higher than that using the MLD approach for this equilibrium example. 
</td>
<td width="400px">

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_MLD.png)

</td>
</tr>
  </tbody>
</table>

# Nonlinear Reachability

The [exampleNonlinear.m](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/examples/Nonlinear_Reachability/exampleNonlinear.m) demonstrates how nonlinear functions, and systems with nonlinear dynamics, can be outer-approximated to conduct closed-loop reachability analysis. In this example, a discrete-time system with 2 states and 1 input is considered, where the dynamics are nonlinear due to a $sin(x)$ function. The nonlinear system is in closed-loop with a saturated Linear Quadratic Regulator (LQR) control law. The nonlinear $sin(x)$ function is bounded with a hybrid zonotope, which is then used to generate a hybrid zonotope for the open-loop state-update set for the dynamic system. When combined with a hybrid zonotope representation of the LQR controller, the closed-loop reachable sets are computed. These reachable sets provide outer-approximations of the reachable sets for the original nonlinear system. 

![hybrid zonotope](https://github.com/ESCL-at-UTD/zonoLAB/blob/main/dev/figures/Examples_nonlinear.png)

Note that this example takes roughly 25 minutes to run, but 99% of this time is spent plotting the 15 reachable sets due to the large number of non-empty leaves. All other calculations are performed in around 15 seconds. 
