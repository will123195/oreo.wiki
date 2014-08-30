### Create triggers that replicate data to Redis

1. Install [PostgreSQL Redis Extension](https://bitbucket.org/IVC-Inc/redis_wrapper) 

2. Create Triggers on each table to "replicate" writes to Redis
```sql
CREATE OR REPLACE FUNCTION authors_redis() RETURNS trigger AS
$body$
DECLARE
  redis_key VARCHAR;
  pk_val VARCHAR;

  pk CURSOR FOR
    SELECT c.column_name, c.data_type
    FROM information_schema.table_constraints tc 
    JOIN information_schema.constraint_column_usage AS ccu USING (constraint_schema, constraint_name) 
    JOIN information_schema.columns AS c ON c.table_schema = tc.constraint_schema 
      AND tc.table_name = c.table_name AND ccu.column_name = c.column_name
    WHERE constraint_type = 'PRIMARY KEY' 
    AND tc.table_name = TG_TABLE_NAME;

BEGIN
  redis_key = TG_TABLE_NAME || ':';

  FOR row IN pk LOOP
    IF (redis_key is not null) THEN
      redis_key = redis_key || ',';
    END IF;
    
    EXECUTE 'SELECT (' || quote_literal(row) || '::' || TG_RELID::regclass || ').' || quote_ident(row.column_name) || '::varchar' INTO pk_val;
    
    redis_key = redis_key || pk_val;
  END LOOP;

  SELECT redis_command(0, 'SET %s %s', redis_key, row_to_json(NEW));
  RETURN null;
END;
$body$
LANGUAGE 'plpgsql';

CREATE TRIGGER authors_redis_tr
  AFTER INSERT OR UPDATE OR DELETE
  ON authors FOR EACH ROW
  EXECUTE PROCEDURE authors_redis();
```
*Note:* The table name `authors` appears 4 times in the above example.