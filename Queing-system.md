# Spent hours

```
saldo -b
```


# Interactive submission for testing

```
srun --gres=gpu:1 --pty bash
```

Note that the prompt changes indicating a different node!

# Submission

```
srun  --gres=gpu:1  python diala.py
```

# Check what's running

```
squeue -u $USER
squeue -A iscrc_gsnsdr2
```

# Cancel

```
scancel <JOB_ID>
```


