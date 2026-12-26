# Sub-programs

There are two types of sub-programs:

* Procedures - Do not return a value

* Funstions - Return a value

When a sub-program is defined it can have zero, one, or more parameters.
These are known as formal parameters.
Formal parameters receive the values supplied by the actual parameters when the sub-program is called.

Sub-programs can use local and global variables.


## Scope

The scope of a variable is the part of a program in which the variable can be accessed by name.


### Local variables

- Defined within a sub-program.

- Accessible within that sub-program.

- Can have the same name as local variables in other sub-programs without interfering with them.

- Formal parameters are local to their sub-program.


### Global variables

- Defined outside the sub-programs.

- Can be accessed by different sub-programs, subject to the rules of the programming language.

- Can make a program more difficult to maintain, test and debug when multiple sub-programs depend on them or change them.


### Example

``` python
def doubleNumber(number: int) -> int:
    """Double the value supplied."""

    # Initialise local variable
    result: int = 0

    # Calculate result
    result = number * 2

    # Return result
    return result


def main() -> None:
    """Main program."""

    # Initialise local variables
    number: int = 5
    answer: int = 0

    # Double number
    answer = doubleNumber(number)

    # Display result
    print(answer)
```
