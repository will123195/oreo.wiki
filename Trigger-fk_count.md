This will keep `author.book_count` always in sync with the number of books the author has.

```
CREATE TRIGGER update_count
  AFTER INSERT OR UPDATE OF author_id OR DELETE 
  ON public.books FOR EACH ROW 
  EXECUTE PROCEDURE public.fk_count('authors', 'book_count', 'author_id');
```

```
CREATE OR REPLACE FUNCTION public.fk_count() RETURNS trigger AS
$body$
DECLARE
  old_id TEXT;
  new_id TEXT;
BEGIN
  IF TG_OP != 'DELETE' THEN
    EXECUTE 
    'SELECT (' || quote_literal(NEW) || '::' || TG_RELID::regclass || ')' || '."' || TG_ARGV[2] || '"' INTO new_id;
    IF new_id IS NOT NULL THEN
      EXECUTE
      ' UPDATE "' || TG_ARGV[0] || '"' ||
      ' SET "' || TG_ARGV[1] || '" = ( ' ||
        ' SELECT count(*) ' ||
        ' FROM "' || TG_TABLE_NAME || '"' ||
        ' WHERE "' || TG_TABLE_NAME || '"."' || TG_ARGV[2] || '"' || ' = ' || new_id || 
      ' )' ||
      ' WHERE "' || TG_ARGV[0] || '".id ' || ' = ' || new_id;
    END IF;
  END IF;

  IF TG_OP != 'INSERT' THEN    
    EXECUTE 
    'SELECT (' || quote_literal(OLD) || '::' || TG_RELID::regclass || ')' || '."' || TG_ARGV[2] || '"' INTO old_id;
    IF old_id IS NOT NULL THEN
      EXECUTE
      ' UPDATE "' || TG_ARGV[0] || '"' ||
      ' SET "' || TG_ARGV[1] || '" = ( ' ||
        ' SELECT count(*) ' ||
        ' FROM "' || TG_TABLE_NAME || '"' ||
        ' WHERE "' || TG_TABLE_NAME || '"."' || TG_ARGV[2] || '"' || ' = ' || old_id || 
      ' )' ||
      ' WHERE "' || TG_ARGV[0] || '".id ' || ' = ' || old_id;
    END IF;
  END IF;

  RETURN null;
END;
$body$
LANGUAGE 'plpgsql'
VOLATILE
CALLED ON NULL INPUT
SECURITY INVOKER
COST 100;
```