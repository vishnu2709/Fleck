Jobs
=======

Job Submission Basics
---------------------

In most computing clusters, users run their code by submitting a *job script* — a file that tells the system what to run, where to run it, and what resources are needed. This script acts like a formal request: you specify the command to execute, the number of CPUs or GPUs, how much time you expect the job to take, and any other requirements.

Once submitted, your job enters a queue alongside others. A scheduler then decides when and where each job runs, based on available resources and job priorities.


Submitting a job
------------------
Fleck uses SLURM as the job scheduler. SLURM requires the job scripts to be in a specific format. Here's a example job script

.. code-block:: tcsh

  #!/bin/bash

  # This specifies the name of the job
  #SBATCH --job-name=lammps 

  # specify run directory (by default this is current working directory, do not use this command unless 
                           you want the job to run in a custom directory different from the one you are submitting the script from)
  #SBATCH --chdir=/home/vishnura/lammps_test

  # specify the file to write stdout to 
  #SBATCH --output=p3ht.out

  # specify the file to write stderr to
  #SBATCH --error=tetra.err

  # specify how many nodes you want
  #SBATCH --nodes=1

  # specify how many tasks you want (this can be interpreted as the number of independent processes you want to run)
  #SBATCH --ntasks=48

  # specify num CPUs per task
  #SBATCH --cpus-per-task=1

  # If this seems overwhelming, as a default, just use --ntasks and set --cpus-per-task=1

  # Specify which partition to submit your job to (wither cpu or gpu)
  #SBATCH -p cpu

  # Loading the modules I need
  module load mpich/ge/gcc/64

  # Here is the actual code that I want to run
  mpirun -np 48 /home/vishnura/lammps-4Jul2026/build/lmp -in MD_Simulation.in -screen stdout

Please do not take the actual inputs values of these scripts seriously - they are just to demonstrate the different SLURM commands. What names you should pick, what partition to use, number of nodes/cores etc are all highly dependent on the specific job you want to do. We can run this script by 
    
.. code-block:: console

   (base) [vishnura@fleck lammps_test]$ sbatch slurm_test 
    Submitted batch job 25915


You can see all the current jobs in the queue using the ``squeue`` command, including the one we just submitted.

.. code-block:: console

    (base) [vishnura@fleck lammps_test]$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
  25491_[73-99%12]       cpu  NRed_IP huihang2 PD       0:00      1 (JobArrayTaskLimit)
  25490_[79-99%12]       cpu  NRed_IP huihang2 PD       0:00      1 (JobArrayTaskLimit)
  25477_[67-99%12]       cpu  NRed_IP huihang2 PD       0:00      1 (JobArrayTaskLimit)
  25516_[76-99%12]       cpu  NRed_IP huihang2 PD       0:00      1 (JobArrayTaskLimit)
      25584_[1-24]       cpu twfollow    ps126 PD       0:00      1 (DependencyNeverSatisfied)
             25915       cpu   lammps vishnura  R       0:24      1 compute16
          25491_72       cpu  NRed_IP huihang2  R      13:19      1 compute18
             25909       cpu cosmors- jingdan2  R      23:09      1 compute12
             25907       cpu moments-  jinwon3  R      32:25      1 compute13


The state ``R`` means that the job is running. If the status is ``PD``, that means the job is pending i.e waiting to run. If you cannot see your job in the queue, it means that it has finished running (successfully or otherwise). 

Partition
--------

There are two partitions on Fleck

1. ``cpu`` : This is the partition for the CPU nodes. 
3. ``gpu`` : This is the partition for the GPU nodes.


Interactive Jobs
------------------
You can also request an interactive job by using the salloc command - here is a simple example with a request of 1 task on 1 node for 10 minutes.

.. code-block:: console

   (base) [vishnura@fleck lammps_test]$ salloc -N 1 -n 1 -t 10:00
   salloc: Granted job allocation 25926
   salloc: Nodes compute12 are ready for job
   (base) [vishnura@fleck lammps_test]$ 

Fleck will keep you on the login node, but anything you execute will now run on the node compute12.
