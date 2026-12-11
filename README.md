# Supabase -> MongoDB migration (Project SENTINEL)

Moves a sample of the SENTINEL fraud dataset from Supabase/Postgres into two
MongoDB collections, then demonstrates the required CRUD, indexing, and
aggregation operations against the result.

## 1. Atlas setup (one-time, do this yourself)

1. Create a free cluster at <https://cloud.mongodb.com> (M0 tier).
2. Database Access -> add a database user with read/write on any database.
3. Network Access -> add your current IP (or `0.0.0.0/0` for a classroom VM).
4. Database -> Connect -> Drivers -> Python -> copy the `mongodb+srv://...` URI.

> `MongoDB_with_Python/Base building track MongoDB.ipynb` has a real cluster
> user/password hardcoded in plain text in cell 1. Treat that password as
> compromised and rotate it in Atlas (Database Access -> Edit -> Edit Password)
> rather than reusing it here.

## 2. Setup

```
pip install -r requirements.txt
copy .env.example .env
```

Fill in `.env`:
- `SUPABASE_URL` / `SUPABASE_KEY` - copy these two from
  `../../Project SENTINEL/supabase_db_kit/.env` (the publishable key is enough;
  this script only reads).
- `MONGO_URI` / `MONGO_DB` - your own Atlas connection string from step 1.

## 3. Run it

```
run the supabase_to_mongodb.ipynb --this will load the customer and transactions collections to the MongoDB cluster.

## Design: two collections, what's embedded vs. referenced

**`customers`** - one document per customer, with that customer's **devices
embedded** as a sub-array (`device_id`, `device_kind`, `is_synthetic`,
`first_seen`, `last_seen`, `txn_count`):

- Access pattern: "show me this customer" always wants their known devices
  in the same read - no second query or `$lookup` needed.
- Bounded size: a customer realistically touches a handful of devices, never
  thousands, so the array can't blow past MongoDB's document size limit.
- Device sub-documents are tiny, so the cost of occasionally duplicating one
  across customers who share a device is negligible. (Device sharing *across*
  customers - the fraud-relevant case - is already precomputed upstream as
  `distinct_customers_per_device_7d` in the Supabase `features` table, so a
  normalized, independently-queryable `devices` collection isn't needed here.)

**`transactions`** - one document per transaction, with `customer_id` and
`device_id` kept as plain **reference** fields (not embedded):

- Both are many-to-many with transactions (one customer/device, many
  transactions), so embedding a transaction into a customer or device would
  duplicate the transaction itself - the thing both required aggregations
  scan over.
- The fraud **label**, in contrast, *is* embedded into each transaction
  (`label.fraud_label`, `label.label_source`, ...): it's a strict 1:1 with the
  transaction (same as Supabase's `labels` table, keyed by `transaction_id`)
  and is always needed together with the transaction for the fraud-rate
  aggregation, so there's no normalization trade-off to make there.

`merchant_category` / `merchant_location` are carried over already-flattened,
matching how the source `transactions` table in Supabase stores them (a
denormalized snapshot, not a live join to `merchants`).

## Files

- `migrate.py` - pulls the sample from Supabase, builds the two collections, upserts into Mongo.
- `demo_queries.py` - `insert_one`/`insert_many`/`find`+projection/`update_many`/`delete_one`,
  index creation with `explain()` before/after, and the two aggregation pipelines
  (fraud rate per `merchant_category`; top 10 customers by spend in their last 24h of activity).
