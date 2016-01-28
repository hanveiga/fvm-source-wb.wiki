###Preserving equilibrium solution:
Note:
curve 1: eq state
curve 2: numerical solution


Error at t=0.2 (u - u-eq)
FVM with no balancing / Perfect balancing:

<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertub.png" width="300px">
<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertub_eql.png" width="300px">

Residual Distribution with limiter / No limiter:


<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/rd_2_t_02.png" width="300px"> 
<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/rd_1_t_02.png" width="300px">

Pressure at t=1

<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_1_fvm.png" width="300px"><img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_1_bc_cor.png " width="300px">

Residual Distribution with nonlinear limited lf / LF limited

<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/rd_pres_2_t_1.png" width="300px"> 
<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/rd_pres_1_t_1.png" width="300px">

Pressure at t=100

<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_100_fvm.png" width="300px"><img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_100_bc_cor.png" width="300px">

Residual Distribution with nonlinear limited lf / LF limited

<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/rd_pres_2_t_100.png" width="300px">




###Equilibrium solution with big perturbation:
(gaussian pulse scaled at 0.01)

FVM with no balancing / Perfect balancing:


<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertubation_10-2_fvm.png" width="300px"><img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertubation_10-2_eql.png" width="300px">

###Equilibrium solution with small perturbation:
(gaussian pulse scaled at 0.0001)


FVM with no balancing / Perfect balancing:


<img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertubation_10-4_fvm.png" width="300px"><img src="https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/t_02_pertubation_10-4_eql.png" width="300px">