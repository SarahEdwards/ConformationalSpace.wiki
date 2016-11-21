 #!/bin/bash
  2 #PBS -l procs=100
  3 #PBS -o mpiAmber.out
  4 #PBS -e mpiAmber.error
  5 
  6 cd $PBS_O_HOME/Fab2
  7 mpirun sander -O -i 01_Heat.in -o heat1.out -p 1ay1.prmtop -c min2.rst -r heat1.rst -x 01_Heat.mdcrd -ref     min2.rst
