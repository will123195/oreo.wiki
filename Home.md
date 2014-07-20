Welcome to the oreo wiki!

## Advanced Postgres Ideas

### Create triggers that automatically populate arrays of 1-to-many foreign keys

```sql
CREATE OR REPLACE FUNCTION authors_books() RETURNS trigger AS
$body$
BEGIN
  IF TG_OP != 'INSERT' THEN
    UPDATE authors
    SET books = (
      SELECT ARRAY(
        SELECT id
        FROM books
        WHERE author_id = OLD.author_id
        ORDER BY title ASC
      )
    )
    WHERE id = OLD.author_id;
  END IF;
  UPDATE authors
  SET books = (
    SELECT ARRAY(
      SELECT id
      FROM books
      WHERE author_id = NEW.author_id
      ORDER BY title ASC
    )
  )
  WHERE id = NEW.author_id;
  RETURN null;
END;
$body$
LANGUAGE 'plpgsql';

CREATE TRIGGER book_tr1
  AFTER INSERT OR UPDATE OF author_id OR DELETE
  ON books FOR EACH ROW
  EXECUTE PROCEDURE authors_books();
```

### Create triggers that mirror to Redis Foreign Data Wrapper (for high-speed reads)
