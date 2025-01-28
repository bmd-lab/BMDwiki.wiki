# Working on the TAU Supercomputer

## Running long scripts on the POWER cluster (with TMUX)

Usually it is the case that you need to maintain the connection to the cluster to keep a script running. As you begin to run more advanced codes, you may find that the time they take an inconvenient amount of time to complete. This can become especially frustrating if a random drop in the VPN or wifi causes the code to halt and then has to be started again. 

Luckily it is possible to set codes running on the cluster in the background, so that you may disconnect and leave them running. There are several ways to accomplish this but for the POWER server it is recommended to use the "tmux" command.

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

## Running Python on POWER

the following is a job script for running python on the POWER cluster:

```bash
#!/bin/bash
#
# filename: slurm_script
#SBATCH -p power-leeburton
#SBATCH --account=power-leeburton-users

# Set name of submitted job
#SBATCH -J pythonjob 
#SBATCH --time=24:00:00 

#SBATCH --nodes=1 ## how 
#SBATCH --ntasks=1
#SBATCH --mem=120GB

#job
python filename.py > output_file.out
```

It is running on our CPU at the cluster, with the name "pythonjob" (you can change that to whatever you'd like), the job would stop after 24 hours or one day, and it would run on one node with one CPU with 120GB of memory.

You should substitute "filename.py" with the name of your python file.

The output of this jobs will be found in "output_file.out" (of course this could also be changed for your liking).

## Running VASP on POWER

the following is a job script for running VASP on the POWER cluster:

```
#!/bin/bash
#
# filename: slurm_script
#SBATCH --partition=power-leeburton      # Set name of queue partition
#SBATCH --account=power-leeburton-users  # Set name of user account
#SBATCH --job-name=vasprun               # Set name of submitted job
#SBATCH --time=72:00:00                  # Set maximum allowed time to run (format HH:MM:SS)
#SBATCH --nodes=1                        # Set number of nodes
#SBATCH --ntasks=48                      # Set name of tasks
#SBATCH --mem=240GB                      # Set maximum allowed memory

#job
module load intel/rocky8-oneAPI-2023
module load vasp/rocky8-intel-6.4.1

mpirun -n $SLURM_NTASKS vasp_std > output
```

save this text as a file called `<something>.script` and submit it with `sbatch <something>.script`. Here is an explanation of what you're seeing:

    #!/bin/bash
    This specifies the shell interpreter used for the script. In this case, it’s Bash.

    --partition. Every group of the university has their own partition so this is the setting for ours.

    --account specifies the account to charge for resource usage if multiple accounts are available. In theory we can have multiple but for now we share a group account.

    ---job-name assigns a human-readable name to the job, making it easier to identify in the job queue. It can be useful if you want to keep an eye on multiple projects.

    --time
    Sets the maximum runtime for the job. If the job exceeds this limit, it will be terminated.

    --nodes
    Specifies the number of nodes (computers) to allocate for the job.

    --ntasks
    The number of tasks (or processes) that the job will run. Useful for parallel jobs.

    --mem
    Memory allocation per node. You can specify values like 8G (gigabytes) or 1024M (megabytes).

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


##

Congratulations, you have learned how to use work with the POWER cluster. Now you can move on to [Tutorial 10](https://github.com/bmd-lab/tutorials/wiki/Tutorial-10)!