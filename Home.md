# "error": "pq: duplicate key value violates unique constraint \"<table>_id_pkey\"",
## Remove
### ALTER TABLE properties
### DROP CONSTRAINT IF EXISTS prop_id_pkey;
<Br/>
### ALTER TABLE properties
### DROP COLUMN id;
<Br/>
### ALTER TABLE properties
### ADD COLUMN id SERIAL PRIMARY KEY;
<Br/>
## New
### CREATE INDEX properties_id_idx ON properties (id);

