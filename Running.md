## Parallelization

MPI

Pthreads

Total number of measurements


## Hybrid GPU-CPU systems

TBA


## Input files

TBA


## Cooldown

TBA


### <tt>cooldown.py</tt>
We provide a [python script](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py) that generates **directories**, **input files** and **batch scripts** for a cooldown.
By default, this script and the provided template input files are configured for DCA<sup>(+)</sup> calculations of the **2D single-band Hubbard model** with on-site Coulomb interaction *U* and fixed density *d*.

##### Usage

1. Create a **work directory** that contains
    * the script [<tt>cooldown.py</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py),
    * the input templates [<tt>input_sp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_sp.json.in) and [<tt>input_tp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_tp.json.in),
    * and the binaries <tt>main\_dca</tt> and <tt>main\_analysis</tt>.

2. Configure <tt>input\_sp.json.in</tt> and <tt>input\_tp.json.in</tt>:
    * Provide the parameter groups for your selected build options (cluster solver and lattice model).
    * Set the simulation parameters that do **not** contain PLACEHOLDERS (capitalized string values), which will be substituted by `cooldown.py`.
    * If threaded Monte Carlo integration has been enabled, choose an appropriate number of walker and accumulator threads according to your system's specification.

3. Create a **batch script template** in your work directory.  
The file should contain the placeholder <tt>JOBS</tt>, which will be substituted with the schedule of **dca** and **analysis** runs for the cooldown (see example above).
In addition, the following placeholders can be used to specify, for example, the job name or the standard error and output files:
    * `APPLICATION`: dca | analysis
    * `HUBBARDU`: value of the on-site Coulomb interaction *U*
    * `DENS`: value of the density *d*
    * `SIZE`: DCA cluster size

    We proivde batch script examples for SLURM ([GPU](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_gpu/job_daint_gpu.slm), [multi-core](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_mc/job_daint_mc.slm)), [PBS](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/titan/job_titan.pbs) and [local machines](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/local/job_local.sh).

4. Configure the **EDIT**-block of <tt>cooldown.py</tt>:
    * `batch_tmpl`: Filename (including path) of your batch script template.
    * `run_command_dca`: Command (including options) to run (MPI) programs, e.g. `'mpirun -n 8'`. Used to execute `main_dca`.
    * `run_command_analysis` (default value: `run_command_dca`): The run command to execute `main_analysis`. It might differ from `run_command_dca`, if the system's run command contains resources explicitely (e.g. `aprun -n 20 -N 2 -d 8`). The **analysis** runs usuallly require much less resources than the **dca** runs. 
    * Simulation parameters.

5. Execute the python script:

        python cooldown.py

6. Revise the generated batch scripts for the **dca** (`job.dca_*`) and **analysis** (`job.analysis_*`) jobs and adjust resources if necessary.

7. Submit the **dca** batch script, `job.dca_*`.

8. When all **dca** jobs are finished, submit the **analysis** batch script, `job.analysis_*`.
