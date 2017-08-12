## Superconducting transition temperature _T<sub>c</sub>_

The goal of this tutorial is to learn how to run a DCA calculation at the two-particle level and determine phase transition temperatures from its output.  
We will study supercondictivity in the 2D single-band Hubbard model and use the DCA method to compute the superconducting transition temperature _T<sub>c</sub>_ for a 2x2 cluster.

Estimated runtime: 100 min (2.8 GHz Intel Core i7)

1. Configure and build the applications `main_dca` and `main_analysis` with the following options:

        CMAKE_BUILD_TYPE = Release
        DCA_CLUSTER_SOLVER = CT-AUX
        DCA_LATTICE = square
        DCA_POINT_GROUP = D4
        DCA_MODEL = tight-binding
        DCA_RNG = std::mt19937_64  # or std::ranlux48

    In order to speed up the calculation, enable MPI

        DCA_WITH_MPI = ON

    and/or use the pthreaded Monte Carlo solver

        DCA_WITH_THREADED_SOLVER = ON
        DCA_THREADING_LIBRARY = POSIX

2. Use the [cooldown script](https://github.com/eth-cscs/DCA/blob/doc/tools/cooldown/cooldown.py) to generate directories, input files and batch scripts for the DCA calculation. To do so, follow steps 1-5 of the [instructions](https://github.com/eth-cscs/DCA/wiki/Running#cooldownpy) for the script.

    In order to get meaningful results, the total number measurements should be at least 100k. All other simulation parameters (in `cooldown.py,`, `input_sp.json.in`, and `input_tp.json.in`) can remain unchanged.
    
3. Revise the generated batch scripts for the **dca** (`job.dca_*`) and **analysis** (`job.analysis_*`) jobs and adjust resources if necessary.

4. Submit the **dca** batch script, `job.dca_*`.

5. When all **dca** jobs are finished, submit the **analysis** batch script, `job.analysis_*`.


6. When the **analysis** jobs are finished, execute the python script [compute_tc.py]() (add link) in your work directory (i.e. the directory that contains the `T=...` subdirectories) to determine the superconducting transition temperature:

        python compute_tc.py T=*  # Produces plot eigval_vs_temp.pdf.

    The following plot shows reference results for 100k and 100M measurements with error bars obtained from 10 independent calculations.
    
    ![reference plot](https://github.com/eth-cscs/DCA/blob/doc/tutorials/tc/eigval_vs_temp_reference.png)