# package `madhype`

This package provides basic functionality for running MAD-HYPE and ALPHABETR on simulated and real experimental data.

## Subpackages
  * `simulation`: provides functions for generating simulated T cell populations and multicell-per-well sequencing data
  * `analysis`: provides functions and modules for analyzing sequencing data using the MAD-HYPE or ALPHABETR methods
  * `postprocessing`: provides functions for analyzing the results of applying MAD-HYPE and ALPHABETR

## Modules
  * `defaults`: specifies default options for running MAD-HYPE and ALPHABETR

## Functions
  * `run(data, solvers, solver_options, **kwargs)`: analyzes the supplied sequencing data with the specified solvers
  * `simulate_run(solvers, solver_options, **kwargs)`: simulates a T cell population, generates simulated sequencing data from the T cell population, and analyzes the sequencing data with the specified solvers
  * `madhype_solve(data, **kwargs)`: analyzes the given data with the MAD-HYPE method
    * Note: this convenience function is equivalent to calling `analysis.madhype.solve()`.
  * `alphabetr_solve(data, **kwargs)`: analyzes the given data with the ALPHABETR method
    * Note: this convenience function is equivalent to calling `analysis.alphabetr.solve()`.

### `simulate_run(solvers, solver_options, **kwargs)`

The `simulate_run()` function is the simplest way to get started with MAD-HYPE. This function generates a simulated T cell population and simulated sequencing data based on this T cell population, and then runs the specified solvers on the sequencing data.

Inputs:
  * `solvers`: list of string (either `'madhype'` or `'alphabetr'`)
    * Each list entry corresponds to running either MAD-HYPE (`'madhype'`) or ALPHABETR (`'alphabetr'`) on the simulated sequencing data. `'madhype'` or `'alphabetr'` may be included multiple times in the list in order to run analysis multiple times with different settings.
  * `solver_options`: list of dict
    * Each dict contains parameters for the solver specified by the corresponding entry in `solvers`. The parameters available for MAD-HYPE and ALPHABETR are listed in `defaults.madhype_options` and `defaults.alphabetr_options`, respectively. Parameters not specified here will be set to their default values in `defaults`.
  * `**kwargs`:
    * Each key-value pair of `defaults.general_options` can be included here to change the value of any setting from its default value. See ***TODO ADD LINK*** for a full list of available options.

Outputs:
  * `results`:
    * A list of dict with the results of running each solver, processed by the chosen post-processing step.

### `run(data, solvers, solver_options, **kwargs)`

The `run()` function allows the user to run either MAD-HYPE or ALPHABETR on an existing sequencing data set. This data set must be structured as follows:
 is a `dict` that must, at a minimum, have the following key-value pairs:
  * `'well_data'`: a `dict` with key-value pairs:
    *  `'A'`: a list of `N` lists, where `N` is the number of wells and each inner list contains an ID for each &alpha; chain sequenced in that well
    *  `'B'`: a list of `N` lists, where each inner list contains an ID for each &beta; chain sequenced in that well
  *  `'options'`: a `dict` with options used to generate the sequencing data. Required key-value pairs are:
    *  `'num_wells'`: a tuple of the number of wells in each partition; for example, if all wells have the same number of cells (i.e. 1 partition), this should be a 1-tuple with the total number of wells.
    *  `'cpw'`: a tuple of the number of cells per well in each partition. Its length should match that of `well_data['options']['num_wells']`

Note that the &alpha; and &beta; chain IDs may be any hashable object (e.g. int, string). Overlap is allowed between &alpha; chain IDs and &beta; chain IDs.

Additionally, the order of num_wells and cpw are not commutative; that is, if num_wells = (36,60) and cpw = (100,1000), the first 36 elements of well_data['A'] and well_data['B'] will be analyzed as though there are 100 cells/well, and the subsequent 60 elements will be analyzed under 1000 cells/well.

Inputs:
  * `data`: a sequencing data set, structured as described above
  * `solvers`: Same as `simulate_run()`
  * `solver_options`: Same as `simulate_run()`
  * `**kwargs`: Same as `simulate_run()`

Outputs:
  * `results`:
    * A list of dict with the results of running each solver, processed by the chosen post-processing step.

### General and solver-specific options

A full list of the options available to the MAD-HYPE and ALPHABETR solvers, as well as the MAD-HYPE convenience functions, can be found here***TODO INCLUDE LINK***.
