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
We provide a [python script](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py) that generates *directories*, *input files* and *batch scripts* for a cooldown.
By default this script and the provided template input files are configured for DCA<sup>(+)</sup> calculations of the 2D single-band Hubbard model with on-site Coulomb interaction *U* and fixed density *d*.

##### Usage

1. Create a **work directory** that contains:
    * the script [<tt>cooldown.py</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py),
    * the input templates [<tt>input_sp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_sp.json.in) and [<tt>input_tp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_tp.json.in),
    * and the binaries <tt>main\_dca</tt> and <tt>main\_analysis</tt>.

2. Configure <tt>input\_sp.json.in</tt> and <tt>input\_tp.json.in</tt>:
    * Provide the parameter groups for your selected build options (cluster solver and lattice model).
    * Set the simulation parameters that are not specified via **PLACEHOLDERS** (capitalized string values) by `cooldown.py`.
    * If threaded Monte Carlo integration has been enabled, choose an appropriate number of walker and accumulator threads according to your system's specification.

3. Create a **batch script template** in your work directory.  
The file should contain the placeholder <tt>JOBS</tt>, which will be substituted with the schedule of `dca`/`analysis` runs for the cooldown (see example above).
In addition, the following placeholders can be used:
    * `APPLICATION`: dca | analysis
    * `HUBBARDU`: value of the on-site Coulomb interaction *U*
    * `DENS`: value of the density *d*
    * `SIZE`: DCA cluster size

    We proivde batch script examples for SLURM ([GPU](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_gpu/job_daint_gpu.slm), [multi-core](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_mc/job_daint_mc.slm)), [PBS](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/titan/job_titan.pbs) and [local machines](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/local/job_local.sh).

4. Configure the **EDIT**-block of <tt>cooldown.py</tt>:
    * `batch_tmpl`: name (including path) of your patch script template
    * `run_command`: the command (including options) to run (MPI) programs, e.g. `'mpirun -n 8'`
    * simulation parameters

6. Execute the python script with the option `dca`:

        python cooldown.py dca

7. Revise the generated batch script for the `dca` runs, adjust resources if necessary, and submit/execute it.

8. When all <tt>dca</tt> jobs are finished, execute the python script with the option `analysis`:

        python cooldown.py analysis

9. Revise the generated batch script for the `analysis` runs, adjust resources if necessary, and submit/execute it.