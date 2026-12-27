# GROUP BY

`GROUP BY` groups records that contain the same value in one or more specified fields.
One result is returned for each group.
Aggregate functions can be applied to the records within each group.

The following example will return the `species` field from every record.
Values will be repeated if they are repeated in the table.

``` sql
SELECT species
    FROM Pet;
```

The following example groups records that have the same value in the `species` field.
Values will not be repeated, i.e. one row for each group.

``` sql
SELECT species
    FROM Pet
    GROUP BY species;
```

**Note:** When displaying fields alongside aggregate functions, include each field that is not part of an aggregate function in the `GROUP BY` clause.

``` sql
SELECT species,
       MIN(dob),
       MAX(dob)
    FROM Pet
    GROUP BY species;
```


## ORDER BY

`ORDER BY`, if used, must follow `GROUP BY`.

``` sql
SELECT species,
       COUNT(species)
    FROM Pet
    GROUP BY species
    ORDER BY COUNT(species) DESC;
```
