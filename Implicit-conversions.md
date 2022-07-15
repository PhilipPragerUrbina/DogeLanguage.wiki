Such convert.
## Int to Float
Doge has implicit conversions for converting ints to floats. This is when using a binary operator with the float as the left hand operand, or when assigning/initializing.

## Unsupported conversions
Doge deliberately keeps implicit conversions to a minimum. All other conversions are done through explicit conversion functions. Here is some rationale for some of them:


### Floats to Ints
Doge does not support this implicitly because information is lost when converting a float to an int during truncation.

Example: `2.5 -> 2`

### Ints to bools
This is also a narrowing conversion and is not supported implicitly. For example: `27 -> 1`.



