#Hydrostatic case:
t = 0
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/static_no_balance_start_300x300.png)
t = 1 (no balance)
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/static_no_balance_end_300x300.png)
t=1 (perfect balance)
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/static_balance_end_300x300.png)

#Hydrostatic + perturbation:
##perturbation: 0.001
t = 0.25
perfect balance
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/perturbation_balance_end_pert0.001.png)
no balance
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/perturbation_no_balance_end_pert0.001.png)

##perturbation: 0.00001
t = 0.25
perfect balance
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/perturbation_balance_end_pert0.00001.png)
no balance
![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/perturbation_no_balance_end_pert0.00001.png)

Seems to comply with results attained in this paper:
http://epubs.siam.org/doi/pdf/10.1137/140984373

## Raylight Taylor Instability
Incorrect ? Perturbation of interface is not done properly, or need higher discretization order for space?
T = 8.0
100x400 grid

![](https://dl.dropboxusercontent.com/u/7825087/fvm-wiki/2d/ray_pert_6.png)

Details of experiment:
http://www-troja.fjfi.cvut.cz/~liska/CompareEuler/compare8/
http://www.astro.princeton.edu/~jstone/Athena/tests/rt/rt.html