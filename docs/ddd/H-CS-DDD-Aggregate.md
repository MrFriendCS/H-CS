# Aggregate Functions

An aggregate function performs a calculation using a set of values and returns a single result.
Aggregate functions can be used with `GROUP BY` to return a result for each group.


## Minimum / Maximum

The `MIN` keyword is used to find the minimum value in a field, and `MAX` is used to find the maximum.
These work for both numeric and text values.

Find the `dob` of the oldest and youngest pet.

``` sql
SELECT MIN(dob),
       MAX(dob)
    FROM Pet;
```

**Note:** The earliest date of birth belongs to the oldest pet.
The latest date of birth belongs to the youngest pet.


## Average

Calculate the average cost of a vaccine, rounded to two decimal places.

``` sql
SELECT ROUND(AVG(cost), 2)
    FROM Vaccine;
```


## Sum

Calculate the total cost of all vaccinations received by the pet with a `petID` of 14.

``` sql
SELECT SUM(cost)
    FROM Vaccination,
         Vaccine
    WHERE Vaccination.vaxID = Vaccine.vaxID
      AND petID = 14;
```


## Count

Count the number of records in a table that meet the condition.

``` sql
SELECT COUNT(*)
    FROM Pet
    WHERE species = "Rabbit";
```
