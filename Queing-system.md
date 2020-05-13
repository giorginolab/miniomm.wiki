# Manual

https://slurm.schedmd.com/sbatch.html#index


## Spent hours

```
saldo -b
```


## Check what's running

```
squeue -u $USER
squeue -A iscrc_gsnsdr2
```


## Interactive submission for testing

```
srun --gres=gpu:1 --pty bash
```

Note that the prompt changes indicating a different node!

## Submission

```
srun  --gres=gpu:1 -p m100_usr_prod python diala.py
```


## Cancel

```
scancel <JOB_ID>
```

# Technical stuff

```
sinfo     # list partitions
```

