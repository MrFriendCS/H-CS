# Examples

Display the number of vaccinations given to each species during 2020.
Display the species receiving the most vaccinations first.


``` sql
SELECT species,
       COUNT(*) AS Jags
    FROM Pet,
         Vaccination
    WHERE Pet.petID = Vaccination.petID
        AND vaxDate >= "2020-01-01"
        AND vaxDate <= "2020-12-31"
    GROUP BY species
    ORDER BY Jags DESC;
```


Display the ID, name and species of each pet with unpaid vaccinations.
Calculate the total outstanding cost, including 20% VAT, rounded to two decimal places.
Display the highest outstanding cost first.

``` sql
SELECT Pet.petID,
       Pet.name,
       species,
       ROUND(SUM(cost * 1.2), 2) AS [inc VAT]
    FROM Pet,
         Vaccination,
         Vaccine
    WHERE Pet.petID = Vaccination.petID
        AND Vaccination.vaxID = Vaccine.vaxID
        AND paid = FALSE
    GROUP BY Pet.petID,
             Pet.name,
             species
    ORDER BY [inc VAT] DESC;
```
