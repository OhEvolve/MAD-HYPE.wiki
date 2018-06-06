# Sequencing data representation



## dict keys, etc.

## Variable cells per well

### ordering wells

# Cell representation

Cells are represented as 2-tuples, where the first element is a tuple of &alpha; chain IDs and the second a tuple of &beta; chain IDs. For example, a cell with a single &alpha; chain (ID='a1') and a single &beta; chain (ID='b1') would be represented as:

` (('a1',), ('b1',)) `

A dual T cell with two &alpha; chains and a single &beta; chain might be represented as:

` (('a1','a2'), ('b1',)) `

Note that chain IDs may be any hashable object. All chain IDs produced by `generate_cells()` are `int`s, but when creating cell populations manually it may be convenient to use `string` chain IDs (for example, corresponding to the chain's DNA sequence).
