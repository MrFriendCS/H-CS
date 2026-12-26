# Sub-programs

There are two types of sub-programs:

* Procedures - Do not return a value

* Functions - Return a value

When a sub-program is defined it can have zero, one, or more parameters.
These are known as formal parameters.
Formal parameters receive the values supplied by the actual parameters when the sub-program is called.

Sub-programs can use local and global variables.


## Scope

The scope of a variable is the part of a program in which the variable can be accessed by name.


### Local variables

- Defined within a sub-program.

- Accessible within that sub-program.

- Can have the same name as global variables, or local variables in other sub-programs.

- Formal parameters are local to their sub-program.


### Global variables

- Defined outside of sub-programs.

- Can be accessed by different sub-programs, subject to the rules of the programming language.

- Can make a program more difficult to maintain, test and debug when multiple sub-programs depend on them or change them.


### Example

| Variable | Type   | Scope |
| -------- | ----   | ----- |
| number   | Local  | doubleNumber() |
| result   | Local  | doubleNumber() |
| number   | Global | Main program and sub-programs |
| result   | Global | Main program and sub-programs |

When a local variable has the same name as a global variable, the local variable takes precedence within that sub-program.

``` python
def doubleNumber(number: int) -> int:
    """Double the value supplied."""

    # Initialise local variable
    result: int = 0

    # Calculate result
    result = number * 2

    # Return result
    return result


# Main program

# Initialise global variables
number: int = 5
result: int = 0

# Double number
result = doubleNumber(number)

# Display result
print(result)
```
