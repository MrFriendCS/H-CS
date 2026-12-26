# Standard Algorithms

**Note:** The standard algorithms are shown working with a single array but they could equally work with parallel arrays or an array of records.


## Linear search - array

The search continues while the target has not been found and there are still elements to examine.

``` python
names: list[str] = ["Alan", "Beth", "Carl", "Dina"]
found: bool = False
index: int = 0

# Repeat for each value, or until target value found
while not found and index < len(names):

    # Compare current value with target value
    if names[index] == "Eva":
    
        # Set flag to true
        found = True
        
    else:
    
        # Increment index
        index = index + 1

# Display result
if found:

    print("Found at index " + str(index))
else:

    print("Not found")
```

| Target | Result |
| ------ | ------ |
| Alan   | Found at index 0 |
| Carl   | Found at index 2 |
| Dina   | Found at index 3 |
| Eva    | Not found |


## Find minimum (or maximum) - array

Assign the value in the first element as the `minimum`.
Loop from the second element to the end of the array.

Compare each element with the current `minimum`.
If the element is smaller, update the `minimum`.

To find the `maximum`, change the comparison from `<` to `>` and update the variable name and output accordingly.

``` python
heights: list[float] = [1.78, 1.63, 1.89, 1.59]

# Assign first element as minimum
minimum: float = heights[0]

# Repeat for remaining values
for index in range(1, len(heights)):

    # Compare current value with minimum
    if heights[index] < minimum:
    
        # Update minimum value
        minimum = heights[index]

# Display result
print("Minimum: " + str(minimum))
```


## Count occurrences - array

Counts all occurrences.
Every element must be examined because further occurrences may appear later in the array.

``` python
names: list[str] = ["Alan", "Beth", "Carl", "Dina", "Carl"]
count: int = 0

# Repeat for each value
for index in range(len(names)):

    # Compare current value with target value
    if names[index] == "Carl":
        
        # Increment count
        count = count + 1

# Display result
print("Found " + str(count) + " occurrence(s)")
```
