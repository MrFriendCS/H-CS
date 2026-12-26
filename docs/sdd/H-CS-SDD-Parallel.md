# Parallel 1D Arrays

Parallel arrays are two or more arrays that store related data.
Each array contains the same number of elements.
Elements with the same index relate to the same item or entity.


## Initialise parallel arrays

``` python
names: list[str] = ["" for index in range (4)]
ages: list[int] = [0 for index in range (4)]
heights: list[float] = [0.0 for index in range (4)]
```


## Example data

| Name | Age | Height |
| ---- | --- | ------ |
| Alan | 24  | 1.78 |
| Beth | 23  | 1.63 |
| Carl | 22  | 1.89 |
| Dina | 21  | 1.59 |


## Populating Arrays

For Higher CS, 0arallel arrays are normally pupulated using data from an extrenal file.


## Example

``` python
for index in range(len(names):

    print(names(index) + " is " + ages(index) + " years old.")
```
