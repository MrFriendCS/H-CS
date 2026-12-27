# Using the Result of Another Query

It is possible to use the result from an aggregate function in a `WHERE` clause, but not directly.

A `VIEW` is a named query that can be used in the same way as a table within another query.


## Using a result in another query

1. Create a query
2. Create a view
3. Use the result of the view


### Create a query

``` sql
SELECT MIN(dob) AS minDOB
    FROM Pet;
```


### Create a view

Create a view using the previous query.
This will create a temporary view that will be deleted when the database is closed.

``` sql
CREATE TEMP VIEW OldestPet AS
    SELECT MIN(dob) AS minDOB
        FROM Pet;
```


### Use the result of the view

Use the result returned by the view.

Display the name of the oldest pet, together with the name, date and cost of each vaccination it has received.

``` sql
SELECT Pet.name,
       Vaccine.name,
       vaxDate,
       cost
    FROM OldestPet,
         Pet,
         Vaccination,
         Vaccine
    WHERE Pet.petID = Vaccination.petID
      AND Vaccination.vaxID = Vaccine.vaxID
      AND OldestPet.minDOB = Pet.dob;
```


## Subclause (Single query)

**Note** Using subclauses is beyond the scope of the Higher course and will not be assessed.

``` sql
SELECT Pet.name,
       Vaccine.name,
       vaxDate,
       cost
    FROM Pet,
         Vaccination,
         Vaccine
    WHERE Pet.petID = Vaccination.petID
      AND Vaccination.vaxID = Vaccine.vaxID
      AND Pet.dob = (
            SELECT MIN(dob)
                FROM Pet);
```
