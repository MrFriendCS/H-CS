# Substrings

Python does not have pre-defined functions for creating substrings such as `left()`, `right()`, and `mid()`.
Strings can be treated as an array of characters.
Python starts counting from zero.


### Index values


#### Counting from the start

Index values start with `0`, for the first element.

```
Index: 0  1  2  3  4  5  6  7  8  9  10
Value: H  e  l  l  o     W  o  r  l  d
```


#### Counting from the end

Index values start with `-1`, for the last element.

```
Index: -11  -10  -9  -8  -7  -6  -5  -4  -3  -2  -1
Value:   H    e   l   l   o       W   o   r   l   d
```


### Individual character

``` python
# Positive index
print("Hello World"[6])
```

```
W
```

``` python
# Negative index
print("Hello World"[-5])
```

```
W
```

``` python
myString = "Hello World"
myCharacter = myString[1]
print(myCharacter)
```

```
e
```


### Multiple characters

To extract more than a single character a second parameter is used.

```
string[start : stop]
```

**Notes:**

* The `stop` value is always one more than the last character to be included.

* The number of characters selected can be calculated using `stop`-`start`

``` python
print("Hello World"[0:4])
```

```
Hell
```

``` python
myString = "Hello World"
mySubstring = myString[6:11]
print(mySubstring)
```

```
World
```


### Left substring

If the first character is included in a substring then the `start` parameter can be omitted.

``` python
myString = "Hello World"
mySubstring = myString[ :4]
print(mySubstring)
```

```
Hell
```


### Right substring

If the last character is included in a substring then the `stop` parameter can be omitted.

``` python
myString = "Hello World"
mySubstring = myString[6: ]
print(mySubstring)
```

```
World
```

Using negative index values can be easier.

``` python
myString = "Hello World"
mySubstring = myString[-5: ]
print(mySubstring)
```

```
World
```


### Mid substring

``` python
myString = "Hello World"
mySubstring = myString[3:8]
print(mySubstring)
```

```
lo Wo
```
