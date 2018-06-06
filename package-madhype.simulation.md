# package `madhype.simulation`

## Simulation Options

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells. An experiment may also have only a single partition, which means that every well was given the same number of cells. Two options are used to describe this experimental setup:
  * `'num_wells'`: a `tuple` of `int`, containing the number of wells in each partition
  * `'cpw'`: a `tuple` of `int`, containing the cells/well in each partition
`'num_wells'` and `'cpw'` must have the same length. Note that the order of each tuple is important for interpreting sequencing data; simulated sequencing data will use numbers of cells to each well in the order described by each tuple.

These options are given to `simulation.generate_data()` to generate simulated sequencing data. They will *not* be used by `analysis.madhype.solve()` or `analysis.alphabetr.solve()`, which use `'num_wells'` and `'cpw'` specified by the sequencing data object (in `data['options']`).