# Sparse Matrix-Vector Multiplication using CSR (C Implementation)

## Overview

This project implements sparse matrix-vector multiplication using the Compressed Sparse Row (CSR) format in C. It converts a dense matrix into CSR format, performs multiplication with a vector, and verifies correctness against a dense reference implementation using randomized test cases.

The goal is to efficiently compute y = A * x while avoiding operations on zero-valued elements.

---

## Mathematical Operation

y = A * x

Where:
- A is a matrix
- x is a vector
- y is the resulting vector

---

## CSR (Compressed Sparse Row) Format

CSR stores only non-zero elements using three arrays:

1. values[] stores all non-zero values in row-major order  
   Example: values = [5, 8, 2, 1]

2. col_indices[] stores the column index of each non-zero value  
   Example: col_indices = [0, 1, 2, 3]

3. row_ptrs[] stores the start index of each row in values[]  
   Example: row_ptrs = [0, 1, 1, 3, 4]

Interpretation:
- row_ptrs[i] is the start of row i
- row_ptrs[i+1] is the end of row i
- row_ptrs[rows] = total number of non-zeros

---

## Example

Dense matrix:

[ 5 0 0 0 ]  
[ 0 0 0 0 ]  
[ 0 8 2 0 ]  
[ 0 0 0 1 ]

CSR form:

values      = [5, 8, 2, 1]  
col_indices = [0, 1, 2, 3]  
row_ptrs    = [0, 1, 1, 3, 4]

---

## Function Signature

void sparse_multiply(
    int rows,
    int cols,
    const double* A,
    const double* x,
    int* out_nnz,
    double* values,
    int* col_indices,
    int* row_ptrs,
    double* y
);

---

## Parameters

rows: number of rows in matrix  
cols: number of columns in matrix  
A: dense input matrix (row-major order)  
x: input vector  
out_nnz: returns number of non-zero elements  
values: CSR non-zero values  
col_indices: CSR column indices  
row_ptrs: CSR row offsets  
y: output vector  

---

## Algorithm

Phase 1: CSR Compression  
- Scan matrix row by row  
- For each non-zero element:
  - store value in values[]
  - store column index in col_indices[]
  - increment nnz
- row_ptrs[i] marks start of each row
- row_ptrs[rows] = total nnz

Phase 2: Multiplication  
For each row i:
- iterate k from row_ptrs[i] to row_ptrs[i+1]
- accumulate:
  y[i] += values[k] * x[col_indices[k]]

---

## Complexity

Dense multiplication: O(rows * cols)  
CSR multiplication: O(nnz)

Where nnz = number of non-zero elements.

---

## Implementation Details

- Dense matrix stored in row-major order: A[i * cols + j]
- Zero initialization of output vector using memset
- Floating-point tolerance used for comparison (epsilon = 1e-12)
- Near-zero values are ignored during CSR construction

---

## Build

gcc -o run challenge.c -lm

---

## Run

./run

---

## Testing

The program runs randomized tests:
- random matrix sizes
- random sparsity levels
- random input vectors

Each iteration:
- builds dense matrix
- computes reference result
- computes CSR result
- compares with tolerance

Output example:

Iter 12 [32x28, density=0.17, nnz=153]: PASS (Max error: 2.31e-12)

Final result:
All tests passed!

---

## File Structure

.
├── challenge.c
├── README.md

---

## Notes

- CSR improves performance for sparse matrices
- Memory usage scales with nnz, not matrix size
- Suitable for large sparse linear algebra workloads
