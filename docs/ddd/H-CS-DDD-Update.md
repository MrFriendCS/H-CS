# Modify

Increase the cost of all vaccines whose names start with `F` and whose current cost is less than `£30` by `5%`.
Round the new costs to two decimal places.

``` python
UPDATE Vaccine
    SET cost = ROUND(cost * 1.05, 2)
    WHERE name LIKE "F%"
        AND cost < 30;
```