### postgres.conf

```
work_mem = 32MB
shared_buffers = 4GB
maintenance_work_mem = 2GB
full_page_writes = off
autovacuum = off
wal_buffers = -1
```


**Fc**

```
-bash-4.1$ time pg_restore -j 8 --format=c -C -d postgres /tmp/fsdcm_external.sql
```

**Fd**
```
-bash-4.1$ time pg_restore -j 8 --format=d -C -d postgres /tmp/newout.dir/
```


### PG_DUMP | Always Used Format Direcroty With J option

```
-bash-4.1$ time pg_dump -j 8 -Fd -f /tmp/newout.dir fsdcm_external
```

### PG_RESTORE | Always Used tunning for postgres.conf with Format Directory With J option

```
work_mem = 32MB
shared_buffers = 4GB
maintenance_work_mem = 2GB
full_page_writes = off
autovacuum = off
wal_buffers = -1
```

```
-bash-4.1$ time pg_restore -j 8 --format=d -C -d postgres /tmp/newout.dir/
```