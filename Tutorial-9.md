# Working on the TAU Supercomputer

## Running long scripts on the POWER cluster (with TMUX)

Usually it is the case that you need to maintain the connection to the cluster to keep a script running. As you begin to run more advanced codes, you may find that they take an inconvenient amount of time to complete. This can become especially frustrating if a random drop in the VPN or wifi causes the code to halt and then has to be started again. 

Luckily, it is possible to set codes running on the cluster in the background, so that you may disconnect and leave them running. There are several ways to accomplish this but for the POWER server it is recommended to use the "tmux" command.

Tmux is short for "terminal multiplexer", and as the name suggests allows you to operate multiple terminals. 

To start a new screen session type "tmux" and press enter. This will start a new screen session with a blank shell. To close your session type Ctrl+b then x, you will be prompted to kill the window (y/n) so type y to close. To name a new session type 

```bash
tmux new -s myname
```

To create a new window in the current session, press Ctrl+B and then c. To hop between windows press Ctrl_B and then one of the following keys: n for the next window, p for the previous window, [0-9] to window numbered 0 to 9. 

If you press Ctrl+B and then d, you will detach from the session and it any commands will continue to run in the background.

To return to your detached session you can type the following:

```bash
tmux a -t myname
```

You can have multiple screens running in a session. To list them type:

```bash 
$ tmux ls
```

You can see more methods of using tmux at the [link](https://tmuxcheatsheet.com/) 

## The Queue System on the POWER Cluster (SLURM)

If we want to submit long or resource intensive jobs, we use a SLURM queue to efficiently manage and schedule high-performance computing (HPC) resources for those workloads. SLURM ensures optimal resource utilization by allocating compute nodes based on job requirements, enabling fair and efficient sharing of resources across multiple users and projects. To submit to the queue you need a job file.

the following is a job script for running python on the POWER cluster:

```bash
#!/bin/bash
#
# filename: slurm_script
#SBATCH --partition=power-leeburton      # Set name of queue partition
#SBATCH --account=power-leeburton-users  # Set name of user account
#SBATCH --job-name=vasprun               # Set name of submitted job 
#SBATCH --time=24:00:00                  # Set maximum allowed time to run (format HH:MM:SS)
#SBATCH --nodes=1                        # Set number of nodes
#SBATCH --ntasks=1                       # Set name of tasks
#SBATCH --mem=40GB                       # Set maximum allowed memory

ulimit -s 81920

#job
python filename.py > output_file.out
```

You should substitute "filename.py" with the name of your python file. Save this text as a file called `job.script` and submit it with `sbatch job.script`. The output of this jobs will be found in "output_file.out" (of course this could also be changed for your liking). 

Here is an explanation of what you're seeing in the job.script:

#!/bin/bash: this specifies the shell interpreter used for the script. In this case, it’s Bash.

--partition: every group of the university has their own partition so this is the setting for ours.

--account: specifies the account you are using if multiple accounts are available. For now we share a group account.

---job-name: assigns a human-readable name to the job, making it easier to identify in the job queue. 

--time: sets the maximum runtime for the job. If the job exceeds this limit, it will be terminated. You can only ask for up to 10 days.

--nodes: specifies the number of nodes (collection of cpus) to allocate for the job.

--ntasks: the number of tasks (or cpus) that the job will run. Useful for parallel jobs.

--mem: memory allocation per node. You can specify values like 8G (gigabytes) or 1024M (megabytes).

There are additional options that are commonly used but we don't set here. For example:

    --output
    Specifies the file where the job’s standard output (stdout) will be written.

    --error
    Specifies the file where the job’s standard error (stderr) output will be written. 

    --cpus-per-task
    Specifies the number of CPU cores allocated to each task. This is important for multi-threaded applications.

    --mail-type
    Configures when email notifications are sent. Common values are:
        BEGIN: When the job starts.
        END: When the job completes.
        FAIL: If the job fails.
        ALL: All of the above.

    --mail-user
    Specifies the email address to receive job notifications.

    --dependency
    Delays the job until the specified job ID has finished. For example:
        afterok:12345: Start after job 12345 successfully completes.
        afterany:12345: Start after job 12345 completes (success or fail).

## Running VASP on POWER with SLURM
### CPU
the following is a job script for running VASP on the POWER cluster with CPUs:

```bash
#!/bin/bash
#
# filename: slurm_script
#SBATCH --partition=power-leeburton      # Set name of queue partition
#SBATCH --account=power-leeburton-users  # Set name of user account
#SBATCH --job-name=vasprun               # Set name of submitted job
#SBATCH --time=72:00:00                  # Set maximum allowed time to run (format HH:MM:SS)
#SBATCH --nodes=1                        # Set number of nodes
#SBATCH --ntasks=24                      # Set name of tasks
#SBATCH --mem=120GB                      # Set maximum allowed memory

ulimit -s 81920

#job
module load intel/rocky8-oneAPI-2023
module load vasp/rocky8-intel-6.4.1

mpirun -n $SLURM_NTASKS vasp_std > output
```

If you are trying to run an especially big calculation (around 1000 atoms for example) the following scripts seem to work well:

```bash
#!/bin/bash
#
# filename: slurm_script
#SBATCH -p power-leeburton
#SBATCH --account=power-leeburton-users
#SBATCH -J bigslab
#SBATCH --time=99:00:00
#SBATCH --nodes=2
#SBATCH --ntasks=96
#SBATCH --mem=920GB

ulimit -s 81920

#job
module load intel/rocky8-oneAPI-2023
module load vasp/rocky8-intel-6.4.1

mpirun -n $SLURM_NTASKS vasp_std > output
```




### GPU
In our machine, there are 4 GPUs, meaning that if we want each job to use a full GPU, we can only run 4 jobs in parallel—one job per GPU. However, there’s another way to submit job scripts using more than 4 jobs in parallel, and that’s by splitting the GPUs into MIGs (Multi-Instance GPUs).

When you split a GPU into MIGs, you effectively create smaller, virtual GPUs within each physical GPU. This allows you to run multiple smaller jobs on a single GPU. Each MIG partition behaves like an independent GPU with its own memory and compute resources, enabling you to run more jobs in parallel. 

This way, even though there are only 4 physical GPUs, by using MIGs, you can run many more jobs concurrently—up to the number of MIG instances available on each GPU. It’s important to note that the performance of each job might be slightly lower compared to using a full GPU, but this trade-off allows for more efficient resource utilization when running many parallel jobs.

Before we can split a GPU, it must first be configured for splitting by the HPC team. We can split between 1 and 4 GPUs, but currently, only 2 GPUs are configured for this purpose. Each of these two GPUs is divided into 7 MIGs, and because of this, each MIG is allocated 10 GB of memory. This memory allocation for 7 MIGs per GPU is fixed (by the [NVIDIA manual](https://docs.nvidia.com/datacenter/tesla/pdf/NVIDIA_MIG_User_Guide.pdf)). If you wish to change this allocation or the number of MIG's per GPU, it would require assistance from the HPC team.

The following is a job script for running VASP on the POWER cluster using GPU:
```bash
#!/bin/bash
#
# filename: slurm_script
#SBATCH --partition=power-leeburton-gpu      # Set name of queue partition
#SBATCH --account=power-leeburton-users      # Set name of user account
#SBATCH --job-name=vasprun                   # Set name of submitted job
#SBATCH --time=04:00:00                      # Set maximum allowed time to run (format HH:MM:SS)
#SBATCH --ntasks=1                           # Set number of tasks
##SBATCH --gres=gpu:1                        # Set this flag if you want to use full GPU with allocation (1 GPU),2 GPU's available 
##SBATCH --gres=gpu:1g.10gb:1                # Set this flag if you want to use split GPU into MIG with allocation 14 MIG's available (1 GPU with 10 GB memory)
#SBATCH --cpus-per-task=2                    # Set number of CPUs per task
#SBATCH --mem=16GB                           # Set memory allocation for the job

ulimit -s 81920

# Job setup
module load vasp/vasp.6.4.1-hpc_sdk          
echo $CUDA_VISIBLE_DEVICES                   

export PATH=/powerapps/share/rocky9/openmpi-5.0.6/bin:$PATH
export LD_LIBRARY_PATH=/powerapps/share/rocky9/openmpi-5.0.6/lib:$LD_LIBRARY_PATH

export NCCL_P2P_LEVEL=PXB
export OMP_NUM_THREADS=1
export OMP_STACKSIZE=512m
export OMP_PLACES=cores
export OMP_PROC_BIND=close

mpirun -n $SLURM_NTASKS vasp_std > output
```
It’s important to understand that before using this script, you need to decide whether you want to work with a split GPU or a full GPU. Once you’ve made your decision, simply enable the correct flag for the cluster. For example, if you want to use a split GPU, change the following line:

```bash
##SBATCH --gres=gpu:1g.10gb:1
```
to:

```bash
#SBATCH --gres=gpu:1g.10gb:1
```
In essence, you need to change the line from being commented out (with ##) to being active by uncommenting it (with one #).

##

Congratulations, you have learned how to use work with the POWER cluster. Now you can move on to [Tutorial 10](https://github.com/bmd-lab/tutorials/wiki/Tutorial-10)!

