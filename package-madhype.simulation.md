# package `madhype.simulation`

## Modules

  * `cell_generator`: functionality for generating T cell populations
  * `data_generator`: functionality for generating sequencing data from a given T cell population

## Functions

  * `generate_cells(seed = None, **kwargs)`: generates a population of T cells
  * `generate_data(cells, cell_frequencies, seed = None, **kwargs)`: generates sequencing data from the given T cell population information

### Using `generate_cells()`

The function `generate_cells()` generates a population of T cells, as defined by their &alpha; and &beta; chains, from the given parameters. Cell frequencies for each T cell are also assigned based on cell frequency distribution parameters. Each cell is returned as a 

### Using `generate_data()`

## Simulation Options

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells. An experiment may also have only a single partition, which means that every well was given the same number of cells. Two options are used to describe this experimental setup:
  * `'num_wells'`: a `tuple` of `int`, containing the number of wells in each partition
  * `'cpw'`: a `tuple` of `int`, containing the cells/well in each partition
`'num_wells'` and `'cpw'` must have the same length. Note that the order of each tuple is important for interpreting sequencing data; simulated sequencing data will use numbers of cells to each well in the order described by each tuple.

These options are given to `simulation.generate_data()` to generate simulated sequencing data. They will *not* be used by `analysis.madhype.solve()` or `analysis.alphabetr.solve()`, which use `'num_wells'` and `'cpw'` specified by the sequencing data object (in `data['options']`).