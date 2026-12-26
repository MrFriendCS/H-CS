# Functions

A function is a type of sub-program that ***returns*** a value.
A function must be defined before its call is executed.

When a function is defined it can have zero, one, or more parameters.
These are known as formal parameters.
Formal parameters receive the values supplied by the actual parameters when the function is called.

The returned value can be assigned to a variable, used in an expression, passed to another sub-program, or displayed.


## Example - General structure

``` python
def functionName(formalParameter1: dataType, formalParameter2: dataType, ...) -> returnDataType:
    """docstring"""
    
    <function code>
    
    return <result>
```

A function can be called from the main program, or from another sub-program.
The function call can pass zero, one, or more actual parameters to the function.

``` python
functionResult = functionName(actualParameter1, actualParameter2, ...)
```


## Example - No formal parameters

``` python
def pickRandom() -> int:
    """Picks a random number from 1 to 10."""
    
    # Get extra code
    import random
    
    # Initialise local variable
    randomNumber: int = 0
    
    # Pick random number
    randomNumber = random.randint(1, 10)
    
    # Return random number
    return randomNumber
```

This function can be called from the main program, or from another sub-program.

``` python
myNumber = pickRandom()

print("Random number: " + str(myNumber))
```


## Example - One formal parameter

| Formal | Actual |
| ------ | ------ |
| number | 2 |

``` python
def square(number: int) -> int:
    """Calculates the square of a number."""
    
    # Initialise local variable
    squared: int = 0
    
    # Calculate result
    squared = number ** 2
    
    # Return the result
    return squared
```

This function can be called from the main program, or from another sub-program.

``` python
result = square(2)
 
print("Result: " + str(result))
```


## Example - Multiple formal parameters

| Formal | Actual |
| ------ | ------ |
| number | 5 |
| power  | 3 |

``` python
def powerOf(number: int, power: int) -> int:
    """Calculates a number raised to a power."""
    
    # Initialise local variable
    result: int = 0
    
    # Calculate result
    result = number ** power
    
    # Return the result
    return result
```

This function can be called from the main program, or from another sub-program.

``` python
result = powerOf(5, 3)

print("Result: " + str(result))
```


## Return multiple values

A function can return multiple values.
In Python, these values are grouped together in a tuple [term not part of Higher] and can be assigned to individual variables.

``` python
def myData() -> tuple[int, str]:
    """Return an integer and a string."""
    
    # Return a tuple
    return 21, "Tom"
```


``` python
# Assign to a tuple
myTuple = myData()

# Display the tuple
print(myTuple)

# Display individual values
print(myTuple[0])
print(myTuple[1])
```

``` python
# Assign directly to variables
age, name = myData()

# Display values
print(name + " is " + str(age) + " years old.")
```
