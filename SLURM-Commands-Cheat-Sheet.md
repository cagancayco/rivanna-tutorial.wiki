## Logging in
There are several front-ends you can log onto. Any one of these will connect you to Rivanna.

* To let the load-balancer choose for you:
`ssh mst3k@rivanna.hpc.virginia.edu`

* Or use one of these:
```ssh mst3k@interactive.hpc.virginia.edu
ssh mst3k@rivanna1.hpc.virginia.edu
ssh mst3k@rivanna2.hpc.virginia.edu
ssh mst3k@rivanna3.hpc.virginia.edu
ssh mst3k@rivanna5.hpc.virginia.edu
ssh mst3k@rivanna6.hpc.virginia.edu
```

**rivanna4 is a development node for the system admins. Please do not use this.**

The first time you log on you will be asked: 
`Are you sure you want to continue connecting (yes/no)?`

Type `yes` and hit 'Enter'.

**Off-Grounds Connection: You will need to use Cisco Anyconnect UVA Anywhere VPN.**
 
## Allocations and Queues

See how many service units (SUs) are available to you using the `allocations` command.

The number of SUs sometimes takes time to update. To see when this number was last updated, use
`allocations -a groupname`.

To check the availability of resources on Rivanna, use the `queues` command.

## Submitting Jobs

Use `sbatch` to submit jobs to Rivanna.

```sbatch jobscript.slurm```

Use `squeue -u mst3k` or `jobq` to check on the status of your job.
