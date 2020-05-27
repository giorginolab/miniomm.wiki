# Manual

https://slurm.schedmd.com/sbatch.html#index

https://www.cism.ucl.ac.be/Services/Formations/slurm/2016/slurm.pdf

## Spent hours

```
saldo -b
```


## Check what's running

```
squeue -l -u $USER
squeue -l -A iscrc_gsnsdr2

sacct -l -u $USER|less -S

```


## Interactive submission for testing

```
srun --gres=gpu:1 --pty bash
```

Note that the prompt changes indicating a different node!

## Submission

```
# A 4-hour max test queue (free time)
srun  --gres=gpu:1 --time 4:00:00 -p m100_all_serial miniomm 

# A 24-hour max production queue (consumes account time)
srun  --gres=gpu:1 --time 23:30:00 -p m100_usr_prod miniomm
```


## Cancel

```
scancel <JOB_ID>
```

# Technical stuff

```
sinfo     # list partitions
```

