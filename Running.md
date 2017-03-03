## Parallelization

TBA


## Hybrid GPU-CPU systems

TBA


## Input files

TBA


## Cooldown

TBA


### <tt>cooldown.py</tt>
**TODO**: Make all links refer to the master branch.  
For the single-band Hubbard model with on-site Coulomb repulsion *U* and fixed density *d*, we provide a [python script](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py) that generates directories, input files and batch scripts for a cooldown.

**Usage:**  

1. Create a work directory containing the script [<tt>cooldown.py</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py), the input templates [<tt>input_sp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_sp.json.in) and [<tt>input_tp.json.in</tt>](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/input_tp.json.in) and the executables <tt>main_dca</tt> and <tt>main_analysis</tt>.  
2. Configure <tt>input_sp.json.in</tt> and <tt>input_tp.json.in</tt> according to the chosen build options (cluster solver, model, etc.) and your needs. Do not replace *placeholders* (capitalized string values).  
3. Create a batch script template (see the examples for SLURM ([gpu](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_gpu/job_daint_gpu.slm), [multi-core](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/daint_mc/job_daint_mc.slm)), [PBS](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/titan/job_titan.pbs) and [local machines](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/local/job_local.sh)) and set <tt>batch_tmpl</tt> in <tt>cooldown.py</tt> to the template's filename (including the relative or absolute path). The batch script template must contain the placeholder <tt>JOBS</tt>, which will be substituted with the schedule of runs for the cooldown (see example above). In addition, the following placeholders can be used:
	
	| placeholder | replacing variable in <tt>cooldown.py</tt> |
	|:-----------:|:------------------------------------------:|
	| APPLICATION | <tt>application</tt>                       |
	| NODES       | <tt>nodes</tt>                             |
	| WALLTIME    | <tt>walltime</tt>                          |
	| HUBBARDU    | <tt>U</tt>                                 |
	| DENS        | <tt>d</tt>                                 |
	| SIZE        | <tt>Nc</tt>                                |


4. Set <tt>application="dca"</tt> in <tt>cooldown.py</tt>.
5. Configure the rest of the *EDIT*-block. In particular, define the <tt>run_command</tt>, i.e. the command (including options) your machine uses to execute (MPI) programs. The batch script will use it as 

	<tt>run_command ./main_dca ./T=0.1/input_sp.json</tt>
	
6. Execute the python script.
7. Submit/execute the generated <tt>dca</tt> batch script.  
8. When all <tt>dca</tt> jobs are finished, set <tt>application="analysis"</tt> and execute the script again.  
9. Submit/execute the generated <tt>analysis</tt> batch script.
