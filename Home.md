  "error": "pq: duplicate key value violates unique constraint \"<table>_id_pkey\"",
## Remove
-
ALTER TABLE properties
DROP CONSTRAINT IF EXISTS prop_id_pkey;
-
ALTER TABLE properties
DROP COLUMN id;
-
ALTER TABLE properties
ADD COLUMN id SERIAL PRIMARY KEY;

## New
-
CREATE INDEX properties_id_idx ON properties (id);

