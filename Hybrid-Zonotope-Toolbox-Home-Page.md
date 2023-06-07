Welcome to the Hybrid_Zonotope_Toolbox_alpha wiki!


$$\mathcal{Z} = \lbrace z = c + G_c \xi_c + G_b \xi_b \ | \ A_c \xi_c + A_b \xi_b = b, \ \|| \xi_c \||_\infty \leq 1, \xi_b \in \lbrace -1, 1 \rbrace^{n\_{g,b}} \rbrace $$


[[https://github.com/ESCL-at-UTD/Hybrid_Zonotope_Toolbox_alpha/blob/main/figure_conZono.png]]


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