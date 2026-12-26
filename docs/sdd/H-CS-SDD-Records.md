# Records

A record is a data structure that groups together related data items, called fields.
Each field has a name and a data type.
The fields can have different data types.

A record is defined using named fields, which can have default values.
In Python, these fields are accessed as attributes.

``` python
# Get extra code
from dataclasses import dataclass

@dataclass
class Person:
    """A record to represent a person."""
    name: str = ""
    age: int = 0
    height: float = 0.0
```

Individual records can be created, either with default values, or with specified values.

``` python
person1: Person = Person()

person2: Person = Person("Beth", 23, 1.63)
```

Field values can be accessed using the form:

```
recordName.fieldName
```

A field value can be retrieved from a record.

``` python
name = person2.name

print(name)
```

A field value can be updated.

``` python
person2.age = person2.age + 1

print(person2)
```


## Array of records

Each element in an array of records must contain an independent record.
Creating a new record during each iteration of a loop ensures that changing one record does not affect another.

``` python
# Create an array of 4 records
people: list[Person] = [Person() for index in range(4)]
```

``` python
# Update name in first record
people[0].name = "Alan"


# Update age in first record
people[0].age = 24

# Update height in first record
people[0].height = 1.78

# Update second record
people[1] = Person("Beth",  23,  1.63)

# Update third record
people[2] = Person("Carl",  22,  1.89)

# Update last record
people[3] = Person("Dina",  21,  1.59)
```

``` python
# Display array of records
print(people)

# Display second record
print(people[1])

# Display age in second record
print(people[1].age)

# Display first 2 characters of name in second record
print(people[1].name[ :2])
```


### Traverse an array of records

``` python
for index in range(len(people)):

    # Get values
    name = people[index].name
    age = people[index].age
    
    # Display name and age
    print(name + " is " + str(age) + " years old.")
```
