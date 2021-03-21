# Manual

https://slurm.schedmd.com/sbatch.html#index

https://www.cism.ucl.ac.be/Services/Formations/slurm/2016/slurm.pdf

## Spent hours

    saldo -b


## Check what's running

My jobs

    squeue -l -u $USER

My colleagues'

    squeue -l -A iscrc_gsnsdr2

Details of present and past runs

    sacct -l -u $USER|less -S


## Interactive submission for testing

    srun --gres=gpu:1 --pty bash

or

    srun --gres=gpu:1 --pty miniomm [parameters]



Note that the prompt changes indicating a different node!

## Submission

A 4-hour max test queue (free time)

    sbatch  --gres=gpu:1 --time 4:00:00 -p m100_all_serial miniomm 


A 24-hour max production queue (consumes account time)

    sbatch  --gres=gpu:1 --time 23:30:00 -p m100_usr_prod miniomm


## Submitting multiple steps

The `sbatch_many <NUM> <ARGS>` utility creates a chain of jobs, i.e. one which 
starts when the other ends (even with error). It's useful for runs which don't fit the 24h limit. 
Note that cancelling jobs will only cancel one step - the dependents will run nevertheless
if you don't cancel them too.

Example usage:

    sbatch_many 4 --gres=gpu:1 --time 4:00:00 miniomm

Or, for the long queue:

    sbatch_many 4 --gres=gpu:1 -p m100_usr_prod --time 23:30:00 miniomm


## Cancel

    scancel <JOB_ID>


## In case of multiple accounts

Put this in `.bashrc`...

```
export SLURM_ACCOUNT=[xxxxxxx]
export SALLOC_ACCOUNT=$SLURM_ACCOUNT
export SBATCH_ACCOUNT=$SLURM_ACCOUNT
```

# Technical stuff

    sinfo     # list partitions


