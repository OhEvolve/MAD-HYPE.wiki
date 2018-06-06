# Getting Started

## Running MAD-HYPE on simulated data
Once installed, MAD-HYPE can be used by importing the package `madhype`. The following script simulates sequencing data for a randomly generated T cell population and analyzes it using both MAD-HYPE and ALPHABETR:

```
## MAD-HYPE/examples/example1.py

# Import MAD-HYPE package
import madhype

# Set up run parameters
solvers = ['madhype', 'alphabetr']
solver_options = [{}, {}] # don't change default parameters

# Run MAD-HYPE with default parameters
results = madhype.simulate_run(solvers, solver_options)

# Print out results
for solver, result in zip(solvers, results):
  print "{} Results:".format(solver)
  print "  Total # Cells:", result['total']
  print "  Chain pairs identified:", result['positives']
  print "  Chain pairs not identified:", result['negatives']
```

## Running MAD-HYPE on existing sequencing data
Existing sequencing data can be supplied to MAD-HYPE using `run()`, which takes a parameter `data` followed by the same parameters as `simulate_run()`. `data` is a `dict` that must, at a minimum, have the following key-value pairs:
  * `'well_data'`: a `dict` with key-value pairs:
    *  `'A'`: a list of `N` lists, where `N` is the number of wells and each inner list contains an ID for each &alpha; chain sequenced in that well
    *  `'B'`: a list of `N` lists, where each inner list contains an ID for each &beta; chain sequenced in that well
  *  `'options'`: a `dict` with options used to generate the sequencing data. Required key-value pairs are:
    *  `'num_wells'`: a tuple of the number of wells in each partition; for example, if all wells have the same number of cells (i.e. 1 partition), this should be a 1-tuple with the total number of wells.
    *  `'cpw'`: a tuple of the number of cells per well in each partition. Its length should match that of `well_data['options']['num_wells']`

Note that the &alpha; and &beta; chain IDs may be any hashable object (e.g. int, string). Overlap is allowed between &alpha; chain IDs and &beta; chain IDs.

The following example script loads sample sequencing data and runs MAD-HYPE on it, using the `run()` function.

```
## MAD-HYPE/examples/example2.py

# Import JSON parser
# This is used to import the sample sequencing data
import json

# Import MAD-HYPE package
import madhype

# Sample sequencing data is stored in JSON format
sequencing_data = json.load('sample_seq_data.txt')

# Set up solver options
solvers = ['madhype'] # only run MAD-HYPE
solver_optiosn = [{}] # use default parameters

# Run solvers
results = madhype.run(sequencing_data, solvers, solver_options)

# Print out results
for solver, result in zip(solvers, results):
  print "{} Results:".format(solver)
  print "  Total # Cells:", result['total']
  print "  Chain pairs identified:", result['positives']
  print "  Chain pairs not identified:", result['negatives']
```
