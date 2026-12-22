# Storage Layouts and Analytics: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| OLTP or OLAP? | OLTP: many small reads and writes of whole rows; OLAP: few huge scans over a few columns. |
| What is a slotted page? | A page with a slot directory at the front and records from the back; rows are addressed by (page, slot). |
| What does the buffer pool do? | Caches recently used pages in memory; large scans can evict the hot ones. |
| Why are column stores fast for analytics? | They read only the needed columns, compress each one well and process batches of values. |
| Which encodings matter? | Run-length, dictionary, delta or frame of reference, plus bit-packing. |
| What is a zone map? | Min and max values per block, letting a scan skip blocks that cannot match. |
| What is a star schema? | One large fact table surrounded by small dimension tables. |
| ETL or ELT? | ETL transforms before loading; ELT loads raw data and transforms inside the warehouse. |

## Pitfalls

- Running heavy analytics on the production OLTP database: big scans evict the hot pages (section 2) and slow every user. Use a replica or a warehouse.
- `SELECT *` on a column store: it reads every column's bytes (section 3), throwing away the main advantage. Name the columns you need.
- Many tiny files (for example a Parquet file per event or per minute): per-file overhead and metadata dominate. Compact into files of a sensible size.
- A poorly chosen sort key or partition key: unsorted data defeats RLE and zone maps (sections 2 and 5), and a high-cardinality partition key creates millions of partitions.
- **Unclear grain.** Decide what one fact row means (one order, or one line of an order) before adding columns; mixing grains makes sums wrong.
- **Adding up things that do not add.** Amounts can be summed; percentages, averages and account balances over time cannot simply be added.

## Self-check

- **What is the difference between OLTP and OLAP workloads?** OLTP means many small reads and writes of whole rows by key, with low latency; OLAP means few large scans and aggregations over a few columns of many rows.
- **Why does a row store read so much unneeded data when scanning one column?** Pages hold whole rows, so the bytes of one column are scattered between other fields and every page must be read.
- **What is a slotted page, and why do slot numbers survive compaction?** A page with a directory of `(offset, length)` slots at the front and records packed from the back; compaction moves records but rewrites only the offsets, so `(page, slot)` addresses stay valid.
- **What does a buffer pool do, and how can a large scan harm it?** It keeps recently used pages in memory. A scan streams many pages through it and can evict the frequently used ones.
- **Why does a column layout use fewer cache lines for the same query?** The CPU fetches 64-byte lines; in a column array each line holds only values the query needs, whereas in a row layout most of each line is other columns (106,250 lines against 28,706 in our example).
- **Does storing data by column change its total uncompressed size?** No. Both hold the same values; only which bytes sit together changes.
- **When is run-length encoding good, and when does it backfire?** Good on sorted, low-cardinality columns (long runs); bad on shuffled or alternating data, where nearly every value starts a new run and the encoding is bigger than the raw data.
- **What is dictionary encoding, and how does it let you filter without decoding?** Replacing each distinct value with a small integer code and keeping a lookup table; to filter `region = 'EU'` you look up the code once and compare integer codes.
- **What is the difference between frame-of-reference and delta encoding?** Frame of reference stores each value as an offset from one base (the minimum); delta stores each value as the difference from the one before.
- **What is late materialisation?** Filtering first and fetching the other columns only for rows that survive.
- **How does vectorised execution reduce overhead?** It does the per-operator overhead once per batch of values instead of once per row.
- **What is a zone map, and why does data order matter for it?** Min and max per block, used to skip blocks that cannot match; if the data is not clustered on the filtered column every block's range is wide and nothing is skipped.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Row Stores and Column Stores](01-row-stores-and-column-stores.md) · [Compression and Fast Scans](02-compression-and-fast-scans.md) · [Warehouses](03-warehouses-star-schemas-and-pipelines.md)
