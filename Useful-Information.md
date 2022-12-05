Scripts & databases that should help jump start any project.

* ZDock database:
* Scripts: helpful AMBER scripts. It's always best to adapt a wheel, rather than reinvent one

###  ZDock Database
[[External] UMass Med ZDock Database](https://zlab.umassmed.edu/benchmark/)

### Scripts
#### Input Scripts
##### 01_heat.in
&cntrl<br> &nbsp; imin = 0,<br> irest = 0,<br> ntx = 1,<br> ntb = 1,<br> cut = 10.0,<br> ntr = 1,<br> ntc = 2,<br> ntf = 2,<br> tempi = 0.0,<br> temp0 = 300.0,<br> ntt = 3,<br> gamma_ln = 1.0,<br> nstlim = 10000,<br> dt = 0.002 ntpr = 100,<br> ntwx = 100,<br> ntwr = 1000<br> / Keep DNA fixed with weak restraints<br> 10.0<br> RES 1 20<br> END<br> END

Remember to change residue numbers

##### 01_min.in
`polyA-polyT 10-mer: initial minimization solvent + ions &cntrl imin = 1, maxcyc = 2000, ncyc = 1000, ntb = 1, ntr = 1, cut = 10.0 / Hold the DNA fixed 500.0 RES 1 20 END END`

Remember to change residue numbers

##### 01_prod.in
`&cntrl imin = 0, irest = 1, ntx = 7, ntb = 2, pres0 = 1.0, ntp = 1, taup = 2.0, cut = 10.0, ntr = 0, ntc = 2, ntf = 2, tempi = 300.0, temp0 = 300.0, ntt = 3, gamma_ln = 1.0, nstlim = 50000, dt = 0.002, ntpr = 100, ntwx = 100, ntwr = 1000 /`

Remember to change residue numbers


