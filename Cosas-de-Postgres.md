# Eliminar todas las FK

```sql
do
$sql$
declare
  v_sentencia text;
begin
  for v_sentencia in 
    SELECT 'ALTER TABLE "'||nspname||'"."'||relname||'" DROP CONSTRAINT "'||conname||'";'
      FROM pg_constraint 
        INNER JOIN pg_class ON conrelid=pg_class.oid 
        INNER JOIN pg_namespace ON pg_namespace.oid=pg_class.relnamespace 
        WHERE contype='f'
      ORDER BY CASE WHEN contype='f' THEN 0 ELSE 1 END,contype,nspname,relname,conname
  loop
    execute v_sentencia;
  end loop;
end;
$sql$;
```