# Vectorized query

## What is Vectorized Execution?

### In row-based execution (traditional DBs), queries are processed row by row.

- Example: for SELECT TotalAmount * 0.18 FROM Orders, the DB takes row1 → multiply → row2 → multiply → row3 → multiply, etc.

- Lots of function calls per row → overhead.

### In vectorized execution (ClickHouse), queries are processed in batches (blocks) of thousands of values (usually ~65,536 values at once).

- Data is columnar, so all values of a column are stored together → ClickHouse can apply one operation on an entire array (vector) instead of looping per row.

- Much fewer function calls, better CPU cache usage, and opportunities for SIMD (Single Instruction, Multiple Data).

```js
CREATE TABLE Orders (
    OrderID Int,
    TotalAmount Float
) ENGINE = MergeTree
ORDER BY OrderID;


| OrderID | TotalAmount |
| ------- | ----------- |
| 1       | 100.50      |
| 2       | 250.75      |
| 3       | 300.00      |
| 4       | 150.00      |


SELECT TotalAmount * 0.18 AS Tax
FROM Orders;
```
 ### Row-by-Row Execution (non-vectorized DB)

- Row 1: 100.50 * 0.18 = 18.09

- Row 2: 250.75 * 0.18 = 45.135

- Row 3: 300.00 * 0.18 = 54.00

- Row 4: 150.00 * 0.18 = 27.00

- Each row requires a function call to perform multiplication.
- If you have 1 billion rows, that’s 1 billion function calls → very expensive.

### Vectorized Execution in ClickHouse

- ClickHouse stores column data like this: 
- TotalAmount = [100.50, 250.75, 300.00, 150.00]

#### When running the query, ClickHouse:

- Reads the column in a batch (vector), e.g., [100.50, 250.75, 300.00, 150.00]

- Applies multiplication in one function call:
```js
multiply([100.50, 250.75, 300.00, 150.00], 0.18)
→ [18.09, 45.135, 54.00, 27.00]
```
- Returns results.

- So instead of 4 function calls, ClickHouse did 1 vectorized operation.

- At large scale (millions/billions of rows), this means orders of magnitude less CPU overhead.

## Why This is Fast

- CPU cache friendly: values are stored consecutively in memory, so CPU can load them in chunks.

- SIMD optimization: modern CPUs can perform operations on multiple numbers simultaneously (e.g., multiply 4–8 floats in one CPU instruction).

- Fewer function calls: instead of 1 call per row, ClickHouse does 1 call per block (~65k rows).

## Real Example with Aggregation

- SELECT AVG(TotalAmount) FROM Orders;

- Row-store DB: adds row1 + row2 + row3 + … (row by row).

- ClickHouse: loads a vector of ~65k values into memory → applies SIMD sum across all of them at once → repeats for next block → divides by count.

- This makes aggregations like SUM, AVG, COUNT, MIN, MAX blazing fast.


## ✅ Summary

- Row execution = process row by row (expensive).

- Vectorized execution = process entire batches of column data at once (efficient).

- ClickHouse uses blocks of ~65k rows, SIMD, and columnar layout → very low CPU overhead + maximum throughput.