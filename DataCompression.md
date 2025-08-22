# How efficient data is stored and compressed in the clickhouse

```js
CREATE TABLE Orders (
    OrderID Int,
    CustomerName String,
    OrderDate Date,
    Status String
);

```

```sql
| OrderID | CustomerName | OrderDate  | Status  |
| ------- | ------------ | ---------- | ------- |
| 1       | Alice        | 2025-08-20 | Shipped |
| 2       | Bob          | 2025-08-20 | Pending |
| 3       | Charlie      | 2025-08-20 | Shipped |
| 4       | David        | 2025-08-21 | Shipped |
| 5       | Emma         | 2025-08-21 | Shipped |
| 6       | Frank        | 2025-08-21 | Pending |
| 7       | Grace        | 2025-08-21 | Shipped |
| 8       | Harry        | 2025-08-21 | Shipped |
| 9       | Ian          | 2025-08-22 | Shipped |
| 10      | John         | 2025-08-22 | Shipped |

```

## 1. How it looks in a Row Store

```js
[1, Alice,   2025-08-20, Shipped]
[2, Bob,     2025-08-20, Pending]
[3, Charlie, 2025-08-20, Shipped]
[4, David,   2025-08-21, Shipped]
...

```

- Each row mixes integers, strings, and dates.

- Compression algorithms can’t exploit patterns well because data types vary and look random.

- For example, "Alice", 2025-08-20, and "Shipped" are very different kinds of data → low compression efficiency.

## How it looks in ClickHouse Column Store

- ClickHouse stores each column separately:

- OrderID: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

- CustomerName: [Alice, Bob, Charlie, David, Emma, Frank, Grace, Harry, Ian, John]

- OrderDate: [2025-08-20, 2025-08-20, 2025-08-20, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-22, 2025-08-22]

- Status: [Shipped, Pending, Shipped, Shipped, Shipped, Pending, Shipped, Shipped, Shipped, Shipped]

## Why Compression is More Efficient in Column Store

```js
[Shipped, Pending, Shipped, Shipped, Shipped, Pending, Shipped, Shipped, Shipped, Shipped]

```

- Out of 10 rows, 8 are "Shipped".

- Instead of storing the word "Shipped" 8 times, compression algorithms (like Run-Length Encoding or Dictionary Encoding) can store it as:

```js
"Shipped" × 8
"Pending" × 2

That’s a 10 → 2 storage reduction (5× smaller) just for one column.

👉 For OrderDate column:

[2025-08-20, 2025-08-20, 2025-08-20, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-21, 2025-08-22, 2025-08-22]

2025-08-20 × 3
2025-08-21 × 5
2025-08-22 × 2

👉 For OrderID column (just integers in sequence):

[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

Start=1, Step=1, Count=10

```
### Why Row Store Can’t Do This

- In a row store, the data looks like:
```js
[1, Alice, 2025-08-20, Shipped]
[2, Bob,   2025-08-20, Pending]
...

- "Alice", "2025-08-20", and "Shipped" are mixed together.

- Even if "Shipped" repeats, the compression algorithm sees it surrounded by unrelated values (integers, names, dates).

- So compression ratio is much lower.
```

## ✅ Summary

- Columnar storage groups similar data types together.

- This makes patterns (repetitions, sequences, low-cardinality values) obvious to compression algorithms.

- Result: higher compression ratios + less disk space + less disk I/O.

- Example: "Shipped" repeated 8 times → stored once with count.

## But if it is storing in the format of dictionary how retrieval happens with select statement

### Step 1. How Dictionary Encoding Works

- Let’s say we store the Status column:

```js
[Shipped, Pending, Shipped, Shipped, Shipped, Pending, Shipped, Shipped, Shipped, Shipped]
```

#### Dictionary encoding splits this into:
- Dictionary Table (unique values):
```js
0 → Shipped
1 → Pending
```
- Encoded Column (integers only): [0, 1, 0, 0, 0, 1, 0, 0, 0, 0]

### 🔹 Step 2. Retrieval Process (SELECT * FROM Orders)

- When you query, ClickHouse does this internally:

Reads the compressed data block ([0, 1, 0, 0, 0, 1, 0, 0, 0, 0]).

- Uses the dictionary mapping:

- 0 → Shipped

- 1 → Pending

- Reconstructs the original sequence: [Shipped, Pending, Shipped, Shipped, Shipped, Pending, Shipped, Shipped, Shipped, Shipped]

- Returns it to the client

### 🔹 Step 3. Why This is Still Efficient

- Dictionary size is small (usually a few unique values).

- Encoded values are integers, which are tiny compared to long strings → fewer bytes to read from disk.

- For aggregation queries (COUNT, GROUP BY, AVG), ClickHouse often doesn’t even need to fully “decompress to strings”

### 🔹 Example in Action

```js
SELECT Status, COUNT(*) 
FROM Orders 
GROUP BY Status;

```

#### Steps:

- ClickHouse scans encoded column: [0, 1, 0, 0, 0, 1, 0, 0, 0, 0].

- Groups counts:

- 0 → 8 times

- 1 → 2 times

- At the end, it looks up dictionary:

- 0 → Shipped

- 1 → Pending

- Final result:
```js
Shipped | 8
Pending | 2

```

#### 👉 Notice: It never had to expand all 10 rows into strings while processing. Only final results use the dictionary.

## ✅ Summary

- Dictionary encoding stores unique values once + integer references.

- On retrieval, ClickHouse maps integers back to strings.

- For analytical queries, ClickHouse often works on the integer codes directly, which is super fast.

- Only when returning results to the client does it fully decode.