# Procedures

A procedure is a type of sub-program that performs a task ***without*** returning a value.
It may display information, write data to a file or update a data structure.
A procedure must be defined before its call is executed.

When a procedure is defined it can have zero, one, or more parameters.
These are known as formal parameters.
Formal parameters receive the values supplied by the actual parameters when the procedure is called.


## Example - General structure

``` python
def procedureName(formalParameter1: dataType, formalParameter2: dataType, ...) -> None:
    """docstring"""
    
    <procedure code>
```

A procedure can be called from the main program, or from another sub-routine.
The procedure call can pass zero, one, or more actual parameters to the procedure.

``` python
procedureName(actualParameter1, actualParameter2, ...)
```


## Example - No formal parameters

``` python
def pickRandom() -> None:
    """Displays a random number from 1 to 10."""
    
    # Get extra code
    import random
    
    # Initialise local variable
    randomNumber: int = 0
    
    # Pick random number
    randomNumber = random.randint(1, 10)
    
    # Display random number
    print("Random number: " + str(randomNumber))
```

This procedure can be called from the main program, or from another sub-routine.

``` python
pickRandom()
```


## Example - One formal parameter

| Formal | Actual |
| ------ | ------ |
| power  | 2 |



``` python
def square(number: int) -> None:
    """Displays the square of a number."""
    
    # Initialise local variable
    squared: int = 0
    
    # Calculate result
    squared = number ** 2
    
    # Display the result
    print("The square of " + str(number) + " is " + str(squared))
```

This procedure can be called from the main program, or from another sub-routine.

``` python
square(2)
```


## Example - Multiple formal parameters

| Formal | Actual |
| ------ | ------ |
| 5      | number |
| 3      | power |

``` python
def powerOf(number: int, power: int) -> None:
    """Displays a number raised to a power."""
    
    # Initialise local variable
    result: int = 0
    
    # Calculate result
    result = number ** power
    
    # Display the result
    print(str(number) + " raised to the power of " + str(power) + " is " + str(result))
```

This procedure can be called from the main program, or from another sub-routine.

``` python
powerOf(5, 3)
```
