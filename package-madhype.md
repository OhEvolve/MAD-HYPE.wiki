# package `madhype`

This package provides basic functionality for running MAD-HYPE and ALPHABETR on simulated and real experimental data.

## Subpackages
  * `simulation`: provides functions for generating simulated T cell populations and multicell-per-well sequencing data
  * `analysis`: provides functions and modules for analyzing sequencing data using the MAD-HYPE or ALPHABETR methods
  * `postprocessing`: provides functions for analyzing the results of applying MAD-HYPE and ALPHABETR

## Modules
  * `defaults`: specifies default options for running MAD-HYPE and ALPHABETR

## Functions
  * `run(...)`: analyzes the supplied sequencing data with the specified solvers
  * `simulate_run(...)`: simulates a T cell population, generates simulated sequencing data from the T cell population, and analyzes the sequencing data with the specified solvers
  * `madhype_solve(...)`: analyzes the given data with the MAD-HYPE method
    * Note: this convenience function is equivalent to calling `analysis.madhype.solve(...)`.
  * `alphabetr_solve(...)`: analyzes the given data with the ALPHABETR method
    * Note: this convenience function is equivalent to calling `analysis.alphabetr.solve(...)`.

### `run(...)` and `simulate_run(...)`
abc