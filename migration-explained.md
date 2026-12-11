# Project SENTINEL: How the Supabase → MongoDB Atlas migration works, step by step

This explains every step in `supabase_to_mongodb_v2.ipynb`: how five SQL tables in Supabase become two MongoDB collections, `customers` and `transactions`, inside **Cluster0** of the SENTINEL Atlas project.

---

## The big picture

**Source (Supabase, Postgres, relational):** five tables linked by IDs.

```
transactions ──customer_id──► customers
     │  └──device_id────────► devices
     └──merchant_id─────────► merchants
labels ──transaction_id─────► transactions   (one fraud_label per transaction)
```

**Target (MongoDB Atlas, document):** two collections, where related data is *embedded* instead of joined.

```
customers     { customer_id, customer_age, home_city, region, created_at, ...,
                devices: [ {device_id, device_kind, is_synthetic}, ... ] }

transactions  { transaction_id, customer_id, device_id, transaction_time, transaction_amount, ...,
                merchant: {merchant_id, merchant_name, merchant_category, merchant_location, is_synthetic},
                fraud_label: 0 | 1 }
```

**Why reshape?** In SQL you join tables at query time. In MongoDB you model for how the data is read. The fraud model reads one transaction and needs its merchant and label together, so those are embedded in the transaction. A customer's devices are read with the customer, so they are embedded there. `merchants`, `devices` and `labels` don't need their own collections.

The pipeline is a classic **ETL**: **Extract** from Supabase → **Transform** in Python → **Load** into MongoDB → **Verify**, then demonstrate CRUD, indexes and aggregations.

---

## Step 0: Prerequisites

- Python packages: `supabase`, `pymongo`, `python-dotenv`.
- An Atlas cluster (Cluster0) with a database user and your IP in the Network Access list.
- A `.env` file next to the notebook (never commit it):

```
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_KEY=<key>
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.<id>.mongodb.net/
MONGODB_DATABASE=<database-name>
```

## Step 1: Imports

| Import | Used for |
|---|---|
| `os`, `load_dotenv` | Read secrets from `.env` into environment variables |
| `datetime`, `timedelta`, `timezone`, `re` | Parse timestamps; build the 24-hour window |
| `Decimal`, `Decimal128` | Store money exactly (no floating-point rounding) |
| `create_client` | Supabase Python client |
| `MongoClient`, `ReplaceOne` | Connect to Atlas; build bulk upsert operations |
| `BulkWriteError`, `OperationFailure` | Handle write errors and "index not found" |
| `pprint` | Readable printing of nested documents |

## Step 2: Load and check the environment variables

`load_dotenv()` reads `.env`. The four values are fetched with `os.getenv`. If any are missing, the notebook stops and names exactly which ones, so you never connect half-configured. Credentials never appear in the code itself.

## Step 3: Connect to both databases

- **Supabase:** `create_client(url, key)` returns a client that talks to the Supabase REST API (PostgREST). No SQL is written; queries are built with methods like `.table().select().order().range()`.
- **MongoDB:** `MongoClient(uri, serverSelectionTimeoutMS=15000)` creates the client; `admin.command("ping")` forces a real round-trip so a bad URI or blocked IP fails here, not halfway through the load. Then the database is chosen from `MONGODB_DATABASE` and the two collection handles are created. MongoDB creates collections lazily on the first write.

## Step 4: Extract a 5,000-transaction sample (pagination)

`fetch_transaction_sample(limit=5000, page_size=1000)`:

1. Asks for rows ordered by `transaction_id` (a stable order is needed so pages don't overlap or skip rows).
2. Uses `.range(start, end)` to fetch 1,000 rows at a time. Supabase caps rows per request, so large reads must be paged.
3. Stops early if a page comes back short (end of table).
4. Raises an error if fewer than 5,000 rows exist, so you never silently migrate a partial sample.

## Step 5: Extract only the related rows (fetch by IDs)

From the 5,000 transactions, the notebook collects the **unique** `customer_id`s, `merchant_id`s, `device_id`s and `transaction_id`s (sets remove duplicates). `fetch_by_ids(table, id_field, ids, batch_size=200)` then fetches matching rows with `.in_(id_field, batch)`, 200 IDs per request so the request URL stays short.

Result in the original run: 1,577 customers, 200 merchants, 1,705 devices, 5,000 labels. The cell prints *fetched vs expected* so a mismatch is visible immediately.

## Step 6: Type-conversion helpers

| Helper | What it does | Why it matters |
|---|---|---|
| `to_datetime()` | Turns `"2024-09-30T18:35:15.602+00:00"` into a timezone-aware `datetime`. Pads fractional seconds to 6 digits for Python 3.9. Assumes UTC if no zone. | PyMongo stores a `datetime` as a BSON **Date**. Dates can be range-queried, sorted and indexed correctly; strings can't be compared reliably. |
| `to_decimal128()` | `790.38` → `Decimal128('790.38')`, via `str()` to avoid float noise. | Exact money values; `$sum` on Decimal128 stays exact. |
| `to_binary_label()` | Normalises `True/False/0/1` to `0`/`1`, rejects anything else. | Fraud labels must be strictly binary for training and the fraud-rate pipeline. |

## Step 7: Build lookup maps (in-memory "joins")

Each list of rows becomes a dictionary keyed by ID (`customer_map`, `merchant_map`, `device_map`, `label_map`). A dictionary lookup is instant, so this replaces SQL `JOIN`s.

Data-quality checks happen here:
- **Duplicate labels:** if any transaction has two rows in `labels`, the notebook stops; one transaction must have exactly one label.
- **Missing customers:** warns if a transaction references a customer that isn't in `customers`.

## Step 8: Work out each customer's devices

Devices are not linked to customers directly in SQL; the link is *observed* through transactions (customer X used device Y). The loop walks every transaction and builds `customer_devices[customer_id][device_id] = {device_id, device_kind, is_synthetic}`. Using a dict keyed by `device_id` means a device used 20 times is stored once. 1,572 customers had at least one known device.

## Step 9: Build the transaction documents

For each of the 5,000 transactions:

1. **Copy** the SQL row (`dict(source_tx)`) so every original column is kept.
2. **Embed the merchant** as a `merchant` sub-document. If a merchant is missing, the ID is collected and the notebook stops after the loop with examples.
3. **Attach the fraud label** from `label_map` as `fraud_label` (0/1), or `None` and counted if missing.
4. **Convert types:** `transaction_time` → BSON Date; `transaction_amount` and `average_transaction_value` → Decimal128.
5. Append to `transaction_docs`.

`_id` is not set, so MongoDB generates an ObjectId. `transaction_id` remains the business key.

## Step 10: Build the customer documents

For each customer: copy the row, convert `created_at` to a date, and add `devices: [...]` from Step 8 (an empty list if none were seen). One summary line is printed after the loop.

## Step 11: Load into MongoDB (idempotent bulk upserts)

1. **Unique indexes first:** `uq_customer_id` on `customers.customer_id` and `uq_transaction_id` on `transactions.transaction_id`. They make each upsert lookup fast and make duplicates impossible.
2. **Build operations:** one `ReplaceOne(filter={business key}, replacement=doc, upsert=True)` per document.
   - If the document exists → it is **replaced** with the new version.
   - If it doesn't → it is **inserted** (upsert).
   - So running the notebook twice gives the same result, never duplicates. That property is called *idempotent*.
3. **`bulk_write(ops, ordered=False)`** sends them in batches (PyMongo splits automatically). `ordered=False` lets MongoDB keep going past a single bad document and run faster.
4. The result prints **upserted** (new), **matched** (already existed) and **modified** (actually changed). A first run shows all upserted; a re-run shows all matched.

## Step 12: Verify the load

Counts that should match the source: 1,577 customers, 5,000 transactions, 5,000 with a binary label, 0 without, and 5,000 with `transaction_time` stored as a **date** (`{"$type": "date"}`). One sample document is printed with a projection to eyeball the shape.

## Step 13: CRUD demo on a scratch collection (`crud_demo`)

Kept separate so the real collections are never touched.

| Operation | What it shows |
|---|---|
| `delete_many({"demo_rec": True})` | Clean start so the section can be re-run |
| `insert_one()` | Insert a single document with a chosen `_id` |
| `insert_many()` (list comprehension) | Insert 5 generated documents in one call |
| `insert_many()` (explicit list) | Same, written out by hand |
| `update_one()` + `$set` | Change one field on one document |
| `update_many()` + `$set` | Change a field on every matching document |
| `delete_one()` / `delete_many()` | Remove one, then clean up the rest |

## Step 14: Read with `find()`, filter and projection

`find({"split": "warmup"}, {"_id": 0, "transaction_id": 1, ...}).limit(6)`
- **Filter** (`{"split": "warmup"}`) works like SQL `WHERE`.
- **Projection** works like the SQL `SELECT` column list: `1` includes a field, `_id: 0` hides the default ID.
- `.limit(6)` works like SQL `LIMIT`.

## Step 15: Show what an index does (explain before / after)

1. Drop the two demo indexes if they exist, so "before" really has no index.
2. Run `explain` with `executionStats` for `{"customer_id": <sample>}`. Without an index the plan is **COLLSCAN**: MongoDB reads all 5,000 documents to return about 15.
3. Create `idx_customer_id` and `idx_transaction_time`.
4. Explain again: the plan becomes **IXSCAN → FETCH**, and docs examined drops to about the number returned (≈15).

The `summarize_explain` helper prints just the stages, `nReturned`, `totalKeysExamined`, `totalDocsExamined` and time, which is what you want to show on screen.

## Step 16: Aggregation 1, fraud rate per merchant category

| Stage | Does |
|---|---|
| `$match` | Keep only labelled transactions (0 or 1) |
| `$group` by `merchant.merchant_category` | Count all transactions; count frauds with `$cond` (1 if label is 1, else 0) |
| `$project` | Rename `_id` → `merchant_category`; compute `fraud / total × 100`, rounded to 2 dp |
| `$sort` | Highest fraud rate first |

In the original run, fraud appeared only in gaming (1.98%), gift_cards (1.70%) and electronics (1.22%).

## Step 17: Aggregation 2, top 10 customers in the last 24 hours

1. Find the latest `transaction_time` in the collection (sort descending, take one).
2. Window = latest − 24 h → latest. "Last 24 hours" means the dataset's last day of activity, since this is historical data.
3. Pipeline: `$match` on the date window (uses `idx_transaction_time`) → `$group` by customer, summing `transaction_amount` and counting → `$sort` by total descending → `$limit 10` → `$project` to clean field names.

Because `transaction_time` is now stored as a real date, this works directly. In the original notebook it was a string, so the date `$match` returned nothing and a `$dateFromString` workaround was needed.

---

## Glossary

- **Embedding:** putting related data inside a document instead of in another table.
- **Upsert:** update if it exists, insert if it doesn't.
- **Idempotent:** running it again gives the same result.
- **Decimal128:** MongoDB's exact decimal type, used for money.
- **COLLSCAN / IXSCAN:** reading every document vs. using an index.
- **Aggregation pipeline:** a list of stages that filter, group and reshape documents, like `WHERE` + `GROUP BY` + `ORDER BY` in SQL.
