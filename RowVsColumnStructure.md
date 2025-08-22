# Row wise date and Column wise data

```js
CREATE TABLE Orders (
    OrderID Int,
    CustomerName String,
    OrderDate Date,
    TotalAmount Float
);

```

## How data is stored in row store

```js
[1, Alice, 2025-08-20, 100.50]
[2, Bob,   2025-08-21, 250.75]
[3, Charlie,2025-08-21,300.00]

```
## How data is stored in columnar store (ClickHouse)

- In a columnar database, each column is stored separately, often compressed.

```js
OrderID:      [1, 2, 3]
CustomerName: [Alice, Bob, Charlie]
OrderDate:    [2025-08-20, 2025-08-21, 2025-08-21]
TotalAmount:  [100.50, 250.75, 300.00]

```

## Query Example

```js
SELECT AVG(TotalAmount) FROM Orders;
```

### Row Store Execution:

- The DB has to read all rows, even though we only need TotalAmount.

- Disk I/O reads:

```js
[1, Alice, 2025-08-20, 100.50]
[2, Bob,   2025-08-21, 250.75]
[3, Charlie,2025-08-21,300.00]

```
- That means 4 columns per row × 3 rows = 12 values read from disk.

- Even though we only care about 3 numbers (TotalAmount).

### Column Store Execution (ClickHouse):

- The DB only reads the TotalAmount column.

- Disk I/O reads:

```js
[100.50, 250.75, 300.00]
```

- That means only 3 values read from disk, instead of 12.

- Plus, since values in the same column are similar, compression is highly effective, further reducing disk I/O.

##  Why this matters in Big Data

- Now imagine a table with 100 columns and 1 billion rows:

- A row store must scan all 100 billion values if you run AVG(TotalAmount).

- ClickHouse (columnar) scans only 1 billion values (just one column).

- That’s a 100× reduction in disk I/O.

## Summary

- Row store = reads all data in rows (wastes I/O when you only need a few columns).

- Column store = reads only needed columns, often compressed.

- That’s why ClickHouse is blazing fast for analytics queries where you typically aggregate on a few columns from huge tables.