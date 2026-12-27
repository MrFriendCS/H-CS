# Computed Values

A computed value is calculated using existing field values when a query is executed.
The calculated value is displayed in the query results.
The original data stored in the table remains unchanged.
An alias can be used to give the calculated value a meaningful column heading.

## Rounding

Values can be rounded using the `ROUND()` function.


## Example

Display the name and cost of each vaccine, together with its cost including 20% VAT.
Round the new value to two decimal places.

``` sql
SELECT name,
       cost,
       ROUND(cost * 1.2, 2) AS [inc VAT]
    FROM Vaccine
    ORDER BY name ASC;
```
