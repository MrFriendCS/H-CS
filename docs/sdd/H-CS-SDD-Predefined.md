# Predefined Functions


## Character to ASCII

Converts a character to an integer.

``` python
myCharacter = "A"

myASCII = ord(myCharacter)

print(myASCII)
```


### Output

```
65
```


## ASCII to character

Converts an integer to a character.

``` python
myASCII = 97

myCharacter = chr(myASCII)

print(myCharacter)
```


### Output

```
a
```


## Floating-point numbers to integers

Converting a floating-point number to an integer truncates the value by removing the fractional part.
It does not round the value.

*Note*: 13 &divide; 5 = 2.6

``` python
myFloat = 13 / 5

myInt = int(myFloat)

print(myInt)
```


### Output

```
2
```


## Modulus

The modulus is the remainder when doing division.

*Note*: 13 &divide; 5 = 2 remainder 3

``` python
myModulus = 13 % 5

print(myModulus)
```


### Output

```
3
```
