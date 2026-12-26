# File handling

CSV and TXT files are both text files and can be opened, read, written and closed using the same file-handling operations.
How the data is processed depends on the way it is organised within the file.

A sequential file is processed in order, starting at the beginning of the file and working through the data one line at a time.

**Note:** Data read from a text file using `readline()` is returned as a string.
If the value represents another data type then it must be cast to that data type.


## Example data

The data used in the examples can be represented in a table:

| Name | Age | Height |
| ---- | --- | ------ |
| Alan | 24  | 1.78 |
| Beth | 23  | 1.63 |
| Carl | 22  | 1.89 |
| Dina | 21  | 1.59 |

It can also be represented as a text file, e.g. `people.csv` or `people.txt`.

```
Alan,24,1.78
Beth,23,1.63
Carl,22,1.89
Dina,21,1.59
```

From the data above:

- Each line represents a record

- Each record contains three fields

- The comma acts as a delimiter between fields
