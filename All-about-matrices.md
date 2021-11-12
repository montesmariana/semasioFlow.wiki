One of the most common classes you will deal with when using the `nephosem` module (and by extension `semasioFlow`) is `TypeTokenMatrix`, which covers both type-level and token-level matrices, either for raw co-occurrences, association matrices or even square distance/similarity matrices. Here you can learn a bit about what you can do with them.

# Matrices and files

Like `Vocab` objects, `TypeTokenMatrix` objects have `load()` and `save()` methods:

```python
from nephosem import TypeTokenMatrix
filename = '/path/to/matrix'
mtx = TypeTokenMatrix.load(filename) # opens a matrix
mtx.save(filename) # saves the matrix
```

This will create an `.npy` and a `.meta` files and compress them together in a `.pac` file (like `.zip`, basically). You can also store them as comma-separated values with `mtx.to_csv(filename)`. Why would you do that? If you want to open a _type_-level matrix in R, it doesn't work unless it's stored as `.csv` (no idea why).

# Matrix components

A `TypeTokenMatrix` has row names, column names and a `numpy` matrix element, all retrievable with corresponding attributes:

```python
mymatrix = mtx.matrix # returns a numpy 2D array
rows = mtx.row_items # returns a list
columns = mtx.col_items # returns a list
mtx2 = TypeTokenMatrix(matrix = mymatrix, row_items = rows, col_items = columns) # creates a matrix again
```

In addition, the `sum()` method gives you marginal frequencies: of the rows for `mymatrix.sum(axis=1)`, of the columns for `mymatrix.sum(axis=2)` and the full sum otherwise. You can use them, transformed to `Vocab` objects, as marginal frequencies for `compute_association`:

```python
from nephosem import compute_association, Vocab
# fullMTX is a co-occurrence matrix across your full corpus
# subMTX is a subset for which you want to compute PPMI values
nfreq = Vocab(fullMTX.sum(axis=1))
cfreq = Vocab(fullMTX.sum(axis=0))
pmiMTX = compute_association(freqMTX = subMTX, nfreq=nfreq, cfreq=cfreq, meas='ppmi')
```

# Subsetting a matrix

You can subset a matrix with the `submatrix()` method, specifying a list of rows and/or a list of columns. Non-existing items will simply be ignored.

```python
rows = ['row1', 'row2', 'row3']
cols = ['col1', 'col2', 'col3']
subset_rows = mtx.submatrix(row = rows)
subset_cols = mtx.submatrix(col = cols)
subset_both = mtx.submatrix(row = rows, col = cols)
```

You can also easily drop all empty rows/columns with the `drop()` method. So, for example, if you have subsetted your matrix by rows and now some columns are empty in all remaining rows, you can clean them out like so:

```python
subset_rows.drop(axis = 1)
subset_cols.drop(axis = 0) #drops empty rows
subset_cols.drop(axis = 0, n_nonzero = 1) # drops rows that only have one non-zero value or less
```

# Other options

The `semasioFlow` module includes a `booleanize()` function that takes a `TypeTokenMatrix` and replaces all non-zero values with 1s to obtain a matrix with only 1s and 0s. The `include_negative` argument (default to `True`) decides whether values *below* 0 are also turned to 1s. For example, if you have a token-context position matrix, where a negative value indicates a position to the left of the target, you want to turn it into a 1. If, instead, you have a PMI matrix and you want to turn negative values into 0s and positive values into 1s, you will set `include_negative = False`.

```python
boolean1 = semasioFlow.booleanize(mtx) # 0s remain 0s and everything else becomes 1
boolean2 = semasioFlow.booleanize(mtx, include_negative = False) # 0s and negative values are 0s, everything becomes 1
```