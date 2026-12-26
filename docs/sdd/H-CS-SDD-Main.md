# main()

The main program (`main()`) controls the overall sequence of a program by calling the appropriate sub-programs.
These sub-programs can also call other sub-programs.

Separating the main program from the other sub-programs makes it easier to test individual procedures and functions.


## Sub-programs

``` python
def myFunction(value1: int, value2: int) -> int:
    """An example function."""
    
    # Calculate and return a value
    return (value1 + value2)


def myProcedure(number: int) -> None:
    """An example procedure."""
    
    # Display the formal parameter
    print("The number is " + str(number))
```


## main() 

``` python
def main() -> None:
    """Code that calls other sub-programs goes here."""
    
    # Initialise variable
    answer: int = 0
    
    # Call a function
    answer = myFunction(1, 2)
    
    # Call a procedure
    myProcedure(answer)
```


## Calling main()

The following code is added at the end of the program.
It only calls `main()` if the code is run directly.
It does not call `main()` if the code is imported by another program.

``` python
if __name__ == "__main__":

    # Run program
    main()   
```
