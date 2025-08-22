# Order by in Clickhouse

## Storage in ClickHouse

- ClickHouse is column-oriented, so data for each column is stored separately:

```js
CREATE TABLE Orders
(
    OrderID Int32,
    Customer String,
    TotalAmount Float32,
    OrderDate Date
)
ENGINE = MergeTree
ORDER BY (OrderDate, OrderID);  -- primary index


OrderID:     [1, 2, 3, 4, ...]
Customer:    [Alice, Bob, Charlie, David, ...]
TotalAmount: [100.50, 250.75, 300.00, 150.00, ...]
OrderDate:   [2025-08-20, 2025-08-20, 2025-08-21, 2025-08-21, ...]

```

## What Happens When You Query with ORDER BY

### Case A. ORDER BY matches the table’s primary key / sorting key
```js
SELECT *
FROM Orders
ORDER BY OrderDate, OrderID;

```

- ClickHouse already stores data sorted on disk by (OrderDate, OrderID) (the ORDER BY in table definition).

- Query engine can read in that order directly — no extra sort needed.

- Super fast 🚀.

### Case B. ORDER BY on another column (not the sorting key)
```js
SELECT *
FROM Orders
ORDER BY TotalAmount;

```

- ClickHouse reads columnar data in blocks (usually ~65k rows per block).

- Inside each block:

- It creates a temporary row structure (tuple of all selected columns).

- Sorts rows within that block by TotalAmount.

- Then, if the result spans multiple blocks:

- It merges sorted blocks (like a merge sort).

- Finally, it streams sorted rows to the client.

- So, ClickHouse can still sort efficiently, but it’s more expensive than using the natural storage order.

## Why Sorting is Still Efficient in ClickHouse

- Vectorized sorting: Sorting is done on arrays of values (e.g., 65,536 values of TotalAmount at once), not row by row.

- Columnar memory access: Since all values of the sort key (TotalAmount) are stored contiguously, they’re very CPU-cache friendly.

- Parallelism: Sorting can be distributed across multiple threads (each sorts a chunk, then merges).

- Partial results: For queries like ORDER BY ... LIMIT 10, ClickHouse avoids sorting the full dataset — it maintains a min-heap of the top 10 as it scans blocks.

## Example Walkthrough

```js
SELECT OrderID, TotalAmount
FROM Orders
ORDER BY TotalAmount DESC
LIMIT 5;
```
### Steps:

- Read column TotalAmount (and OrderID because it’s in SELECT).

- In each block (~65k rows), keep the top-5 by TotalAmount.

- Merge block results to get global top-5.

- Output final 5 rows.

- 👉 This is much faster than fully sorting billions of rows.


## Summary

- ClickHouse stores data in columns, but the table’s ORDER BY (primary index) defines how data is physically ordered on disk.

- If you ORDER BY that same key → no extra sort needed (instant).

- If you ORDER BY another column → ClickHouse sorts in-memory, block by block, using vectorized & parallel algorithms.

- For queries with LIMIT, it uses heap-based top-N algorithms instead of full sort → very efficient.


## Click House vs mySql

```js
| sale\_id | customer\_id | product\_id | amount | sale\_date |
| -------- | ------------ | ----------- | ------ | ---------- |
| 1        | 101          | 501         | 200    | 2025-01-01 |
| 2        | 102          | 502         | 350    | 2025-01-02 |
| ...      | ...          | ...         | ...    | ...        |


SELECT customer_id, amount
FROM sales
ORDER BY amount DESC
LIMIT 10;

```
### Row Store (MySQL/Postgres)

- Data stored row by row on disk.

- To sort by amount, DB must read all rows, extract the amount column plus the rest of the row, put into memory, and sort.

- Even if we only need customer_id and amount, row storage forces scanning full rows.

- Disk I/O = large, CPU = extra sorting cost.

- ➡️ Time grows significantly as row size and table size grow.

### Column Store (ClickHouse)

- Data stored column by column (amount in one file, customer_id in another).

- To execute the query:

- ClickHouse only reads amount column (already compressed & vectorized).

- Performs sorting on compressed blocks of values (SIMD/vectorized operations).
 
- Uses LIMIT 10 → sorts only the top N instead of full dataset.

- After finding top 10 amounts, it fetches corresponding customer_id values from the other column.

- Disk I/O = minimal (only relevant columns).

- Sorting = vectorized & block-based, very fast.

- Extra trick: If table was created with ORDER BY (amount) as primary key, ClickHouse already keeps data partially sorted, so query is even faster.


### Performance Difference

- Row store: Reads ~100M full rows (gigabytes of data), sorts in memory.

- ClickHouse: Reads only amount column (~few hundred MB compressed), sorts vectorized, fetches top 10 IDs.

- This is why ClickHouse can scan billions of rows in seconds while traditional RDBMS would choke.