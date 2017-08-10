## Superconducting transition temperature _T<sub>c</sub>_

The goal of this tutorial is to learn how to run a DCA calculation at the two-particle level and determine phase transition temperatures. More precisely, we will study superconductivity in the 2D Hubbard model.

### Parameters
* U = 6
* d = 0.95
* cluster = [[2, 0], [0, 2]]
* T = [1.0, 0.75, 0.5, 0.25, 0.125, 0.1, 0.09, 0.08, 0.07]
* iters = 6

Build the applications `main_dca` and `main_analysis` preferably in **Release** mode.

Create a work directory containing
* the binaries `main_dca` and `main_analysis`
* the cooldown script and the input templates
* a batch script template

Prepare the input templates.

Prepare the cooldown script.

Prepare the batch script template.

Run the cooldown script with the option `dca` which will generate directories with input files and a batch script for the dca runs. Tweak the batch script if necessary.

When the dca runs are finished, run the cooldown script with the option `analysis` which will generate a batch script with the analysis runs.

Use the python script compute_tc.py to determine the superconducting transition temperature.

See the provided reference data.