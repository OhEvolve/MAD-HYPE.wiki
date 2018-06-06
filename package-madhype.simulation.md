# package `madhype.simulation`

## Modules

  * `cell_generator`: functionality for generating T cell populations
  * `data_generator`: functionality for generating sequencing data from a given T cell population

## Functions

  * `generate_cells(seed = None, **kwargs)`: generates a population of T cells
  * `generate_data(cells, cell_frequencies, seed = None, **kwargs)`: generates sequencing data from the given T cell population information

### `generate_cells(seed = None, **kwargs)`

The function `generate_cells()` generates a population of T cells, as defined by their &alpha; and &beta; chains, from the given parameters. Cell frequencies for each T cell are also assigned based on cell frequency distribution parameters. Cells are represented as 2-tuples, where the first element is a tuple of &alpha; chain IDs and the second a tuple of &beta; chain IDs. For example, a cell with a single &alpha; chain (ID='a1') and a single &beta; chain (ID='b1') would be represented as:

` (('a1',), ('b1',)) `

A dual T cell with two &alpha; chains and a single &beta; chain might be represented as:

` (('a1','a2'), ('b1',)) `

Note that chain IDs may be any hashable object. All chain IDs produced by generate_cells() are `int`s, but when creating cell populations manually it may be convenient to use `string` chain IDs (for example, corresponding to the chain's DNA sequence).

In addition, cell frequencies are returned as a list of floats summing to approximately 1.0.

Inputs:
  * `seed = None`: int or `None`
    * optional seed used to generate random numbers during population generation
  * `**kwargs`:
    * Some key-value pairs of `defaults.general_options` can be included here to alter their default values. A full description of these options are listed below under "Additional Options".

Outputs:
  * `cells`: list of cells, in the format described above
  * `cell_frequencies`: list of floats, describing 

Additional Options:
  * `

Usage Notes:
  * It is not always possible to generate a cell population of an exact size with the given probabilities of &alpha; and &beta; chain sharing. The particular method used to generate the cell population occasionally produces less than the requested number of cells. In this case, additional non-dual cells with no chain sharing are added as needed to get the requested number of cells.

### `generate_data(cells, cell_frequencies, seed = None, **kwargs)`

## Simulation Options

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells. An experiment may also have only a single partition, which means that every well was given the same number of cells. Two options are used to describe this experimental setup:
  * `'num_wells'`: a `tuple` of `int`, containing the number of wells in each partition
  * `'cpw'`: a `tuple` of `int`, containing the cells/well in each partition
`'num_wells'` and `'cpw'` must have the same length. Note that the order of each tuple is important for interpreting sequencing data; simulated sequencing data will use numbers of cells to each well in the order described by each tuple.

These options are given to `simulation.generate_data()` to generate simulated sequencing data. They will *not* be used by `analysis.madhype.solve()` or `analysis.alphabetr.solve()`, which use `'num_wells'` and `'cpw'` specified by the sequencing data object (in `data['options']`).