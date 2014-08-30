### Create triggers that replicate data to Redis

1. Install [PostgreSQL Redis Extension](https://bitbucket.org/IVC-Inc/redis_wrapper) 

2. Create Triggers on each table to "replicate" writes to Redis
```sql
CREATE OR REPLACE FUNCTION authors_redis() RETURNS trigger AS
$body$
DECLARE
  redis_key VARCHAR;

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
    redis_key = redis_key || row.column_name; -- this is not right
  END LOOP;

  SELECT redis_command(0, 'SET %s %s', redis_key, row_to_json(NEW));
  RETURN null;
END;
$body$
LANGUAGE 'plpgsql';

CREATE TRIGGER book_tr1
  AFTER INSERT OR UPDATE OF author_id OR DELETE
  ON books FOR EACH ROW
  EXECUTE PROCEDURE authors_books();
```
