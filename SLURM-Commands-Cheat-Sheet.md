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
rivanna5 and 6 are GPU front-ends.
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

## Modules

### Load Module
Use `module load software-package` to load a module.

### See Available Modules
Use `module avail` to see a list of all available modules.

Use `module spider` to see a list of all available modules with descriptions.

Use `module spider software-package` to see a description of a single module.

Use `module list` to see all modules you have loaded.

### Remove a Module from Your Environment
Use `module remove software-package` to remove a module from your environment.

Use `module purge` to remove all modules from your environment.

## Submitting Jobs

### Submit Job
Use `sbatch jobscript.slurm` to submit jobs to Rivanna.

### Check Job Status
Use `squeue -u mst3k` or `jobq` to check on the status of your job.

### Check Scheduled Start Time of Pending Job
Use `scontrol show job JOBID` to see when your job is scheduled to run.

### Cancel Job
Use `scancel JOBID` to cancel your job.

## Storage

### Check Free Space on /scratch
Use `sfsq` to see how much space you have left on /scratch.

### Check Free Space on Value Storage.
Use `df -h /nv/volXXX/your-value-storage` to see how much space you have left on your value storage.