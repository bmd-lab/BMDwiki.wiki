# Working on the TAU Supercomputer

## Running long scripts on the POWER cluster

Usually it is the case that you need to maintain the connection to the cluster to keep a script running. As you begin to run more advanced codes, you may find that the time they take an inconvenient amount of time to complete. This can become especially frustrating if a random drop in the VPN or wifi causes the code to halt and then has to be started again. 

Luckily it is possible to set codes running on the cluster in the background, so that you may disconnect and leave them running. There are several ways to accomplish this but for the POWER server it is recommended to use the "tmux" command.

To start a new screen session type "tmux" and press enter. This will start a new screen session with a blank shell. To close your session type Ctrl+b then x, you will be prompted to kill the window (y/n) so type y to close. To name a new session type 

``
tmux new -s myname
``

To create a new window in the current session, press Ctrl+B and then c. To hop between windows press Ctrl_B and then one of the following keys: n for the next window, p for the previous window, [0-9] to window numbered 0 to 9. 

If you press Ctrl+B and then d, you will detach from the session and it any commands will continue to run in the background.

To return to your detached session you can type the following:

`` 
tmux a -t myname
``

You can have multiple screens running in a session. To list them type:

 ``$ tmux ls``


You can see more methods of using tmux at the [link](https://tmuxcheatsheet.com/) 

## Running VASP on POWER

the following is a job script for running VASP on the POWER cluster:

```
#!/bin/bash
#
# filename: slurm_script
#SBATCH -p power-leeburton
#SBATCH --account=power-leeburton-users

# Set name of submitted job
#SBATCH -J vasprun 
##SBATCH --time=72:00:00

#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH --mem=240GB

#job
module load intel/rocky8-oneAPI-2023
module load vasp/rocky8-intel-6.4.1

mpirun -n $SLURM_NTASKS vasp_std > output
```

save this text as a file called `<something>.script` and submit it with `sbatch <something>.script`

##

Congratulations, you have learned how to use work with the POWER cluster. Now you can move on to [Tutorial 10](https://github.com/bmd-lab/tutorials/wiki/Tutorial-10)!