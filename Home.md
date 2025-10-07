Welcome to `lmutils`! `lmutils` is an R library that allows for blazingly fast statistical analysis in R, outperforming base R functions and common packages by 4-80x. It provides provides utilities for working with matrices and data frame and is built on top of the [Rust programming language](https://rust-lang.org) for performance and safety. The package provides a way to store matrices in memory and perform operations on them, as well as functions for working with data frames.


## Installation

`lmutils` is not currently available on CRAN, but it can be installed on Linux with the following command. This will also install the [Rust programming language](https://rust-lang.org) which is required for `lmutils`.

```r
curl https://raw.githubusercontent.com/GMELab/lmutils.r/refs/heads/master/install.sh | sh
```

## Important Information

### Terms
- Matrix convertible object - a data frame, matrix, file name (to read from), a numeric column vector, or a `Mat` object.
- List of matrix convertible objects - a list of matrix convertible objects, a character vector of file names (to read from), or a single matrix convertible object.
- Standard output file - a character vector of file names matching the length of the inputs, or `NULL` to return the output. If a single input, not in a list, was provided, the output will not be in a list.
- Join - an inner join means only rows that match in both matrices are kept, a left join means all rows in the left matrix are kept, a right join means all rows in the right matrix are kept.

### File Types
All files can be optionally compressed with `gzip`, `rdata` files are assumed to be compressed without looking for a `.gz` file extension (as is the standard in R).
- `.mat` (recommended, custom binary format designed for matrices)
- `.csv` (requires column headers)
- `.tsv` (requires column headers)
- `.txt` (requires column headers)
- `.json`
- `.cbor`
- `.rkyv`
- `.rdata`
- `.rds`
- `.bed` (requires a corresponding `.bim` and `.fam` file, `lmutils` does not support writing to `.bed` files)