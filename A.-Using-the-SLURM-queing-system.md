# Overview

When you login to a CINECA machine, you are usually in a "login node". There you can run *small*
jobs. This includes, for example, downloading  software using `git`, compiling it, installing
conda, and so on. 

If a process launched on a login node takes too many resources, it is killed automatically. 
To run *longer* processes you will need to use the SLURM queing system, and in particular
launch you executable or interactive session via the `srun` or `sbatch` commands.




## Spent hours

First of all, take note of your "account". This is needed to use the queing system.
The "account" is the first column in the output of...

    saldo -b

If not assigned automatically, pass the  `-A xxx` option to the `srun` and `sbatch` commands 
to specify the project account. (See below how to set it once for all)

## Check what's running

My jobs

    squeue -l -u $USER

My colleagues'

    squeue -l -A iscrc_gsnsdr2

Details of present and past runs

    sacct -l -u $USER|less -S

Historical usage

    sreport -t hours cluster AccountUtilizationByUser  Tree start=2021-06-01 



## Interactive submission for testing

In the following, use the `[--gres=gpu:1]` option to request a GPU. This is needed for 
miniomm, for example.

Purely interactive command: it will allocate an interactive shell.

    srun [--gres=gpu:1] --pty bash

Launch a command with output on the current terminal.

    srun [--gres=gpu:1] --pty miniomm [parameters]

Note that the prompt changes indicating a different node!


## Batch (background) submission

To launch longer running processes, you may want to detach from the 
current terminal and run in background. This is important because 
the "time slot" may take a long while to be assigned.

If the process runs in < 4 hours, you may use the test queue, 
which is "free":

    sbatch  --gres=gpu:1 --time 4:00:00 -p m100_all_serial miniomm 


Otherwise, there is a 24-hour-max production queue (consumes account time)

    sbatch  --gres=gpu:1 --time 23:30:00 -p m100_usr_prod miniomm


## Submitting multiple steps

The `sbatch_many <NUM> <ARGS>` utility (miniomm-specific) creates a chain of jobs, i.e. one which 
starts when the other ends (even with error). It's useful for runs which don't fit the 24h limit. 
Note that cancelling jobs will only cancel one step - the dependents will run nevertheless
if you don't cancel them too.

Example usage:

    sbatch_many 4 --gres=gpu:1 --time 4:00:00 miniomm

Or, for the long queue:

    sbatch_many 4 --gres=gpu:1 -p m100_usr_prod --time 23:30:00 miniomm


## Cancel

This aborts running jobs, or cancels scheduled ones.

    scancel <JOB_ID>

This cancels all of your jobs

    squeue --me -h -o %i|xargs scancel


## In case of multiple accounts

Put this in `.bashrc`...

```
export SLURM_ACCOUNT=[xxxxxxx]
export SALLOC_ACCOUNT=$SLURM_ACCOUNT
export SBATCH_ACCOUNT=$SLURM_ACCOUNT
```

## Technical stuff

    sinfo     # list partitions


# Documentation and further information

https://slurm.schedmd.com/sbatch.html#index

https://www.cism.ucl.ac.be/Services/Formations/slurm/2016/slurm.pdf
