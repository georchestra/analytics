# From 2.0.0 to 2.1.0

`access_logs` is now compressed by `app_name` instead of the per-request `id`, which made compressed chunks bigger than
uncompressed ones. Existing databases have to be migrated manually: stop the analytics CLI cronjob, then run (needs free
disk space for one uncompressed 7-day chunk):

```sql
SELECT remove_compression_policy('analytics.access_logs');

ALTER TABLE analytics.access_logs SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'app_name',
  timescaledb.compress_orderby = 'ts DESC'
);

-- recompress the already compressed chunks with the new settings, one at a time
DO $$
DECLARE
  c regclass;
BEGIN
  FOR c IN
    SELECT format('%I.%I', chunk_schema, chunk_name)::regclass
    FROM timescaledb_information.chunks
    WHERE hypertable_schema = 'analytics' AND hypertable_name = 'access_logs' AND is_compressed
    ORDER BY range_start
  LOOP
    PERFORM decompress_chunk(c);
    PERFORM compress_chunk(c);
    COMMIT;
  END LOOP;
END $$;

-- '1 month' with the helm chart
SELECT add_compression_policy('analytics.access_logs', compress_after => INTERVAL '1 day');
```
