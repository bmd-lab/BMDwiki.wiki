# The University Supercomputer

# Connecting to another computers
To connect to a computer you need to know its address and also have an account that you can log into. We have a server hosted by TAU that we can access for calculations that are especially large or long.

## Connecting to the TAU cluster
To connect to computers on the Tel Aviv University network we first need to connect to the TAU Virtual Private Network or 'VPN'. The VPN for TAU is introduced here: https://computing.tau.ac.il/helpdesk/remote-access/communication/vpn

Once you have installed and connected to the VPN successfully you can return to your Linux terminal.

The command "ssh" is used to connect to another computer, it is shorthand for "secure shell". You can connect to the cluster using the following 

### "ssh (tau-username)@powerslurm-login.tau.ac.il"

you will be prompted to input your password. It will be the same as your TAU email and other university services.

## Establishing passwordless connection  

Whenever we connect to a TAU computer we must connect to the VPN first. But, after that it is possible to link our accounts so that we don't need to input a password every time we want to connect.

To set up this link do as follows. On your own computer type "ssh-keygen -t rsa". It will ask you for a filename for the key, but you can just press enter to keep the default. You will then be prompted to add a passphrase. In most cases this is not necessary so just hit enter again.

Next you should push your key to the server with the command "ssh-copy-id user@somedomain"

##

Congratulations, you have learned how to connect to the TAU server! Now you can see how to send and receive files in [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5)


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