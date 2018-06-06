# module `madhype.defaults`

This module lists the options available to the MAD-HYPE and ALPHABETR solver functions, as well as the convenience functions included in this package. Three `dict`s are included:
  * `general_options`: options not specific to either solver, such as settings for simulating sequencing data
    * Experimental design
      * `'num_wells'` (default: `(96,)`): number of wells in each partition
      * `'cpw'` (default: `(50,)`): number of cells/well in each partition
    * T cell population
      * `'num_cells'` (default: `1000`): number of cells in population
      * `'cell_freq_distro'` (default: `'power-law'`): distribution of cell frequencies ('power-law' or 'constant')
      * `'cell_freq_constant'` (default: `1.0`): power-law distribution shape parameter
      * `'cell_freq_max'` (default: `0.01`): power-law distribution scale parameter
      * `'alpha_sharing_probs'` (default: `0.0`): list of probabilities for each &alpha; chain to be paired with multiple &beta; chains
      * `'beta_sharing_probs'` (default: `0.0`): list of probabilities for each &beta; chain to be paired with multiple &alpha; chains
      * `'alpha_dual_prob'` (default: `0.0`): probability of a cell having two &alpha; chains
      * `'beta_dual_prob'` (default: `0.0`): probability of a cell having two &beta; chains
    * Sequencing data simulation
      * `'chain_misplacement_prob'` (default: `0.0`): probability of a chain being sequenced in the wrong well
      * `'chain_deletion_prob'` (default: `0.1`): probability of a chain failing to be sequenced
    * Output and post-processing
      * `'silent'` (default: `False`): ***TODO***
      * `'visual'` (default: `True`): ***TODO***
      * `'compare'` (default: `False`): ***TODO***

  * `madhype_options`: options specific to the MAD-HYPE solver
    * `'threshold'` (default: `0.1`):
    * `'fdr'` (default: `0.01`):
    * `'prior_alpha'` (default: `1.0`):
    * `'prior_match'` (default: `1.0`):
    * `'silent'` (default: `False`):

  * `alphabetr_options`: options specific to the ALPHABETR solver
    * `'iters'` (default: `100`):
    * `'pair_threshold'` (default: `0.9`):
    * `'silent'` (default: `False`):