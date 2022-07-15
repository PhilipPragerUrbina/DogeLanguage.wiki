
![mintydoge-minty](https://user-images.githubusercontent.com/72355251/179321802-b691e05b-8d93-4086-8273-064ad7d351b0.gif)


Doge comes with a small WIP standard library which is usually located where the doge compiler binary is. Doge will automatically search this directory for libraries. More standard libraries such as threading will be added in the future. The standard library has binding to the c++ standard library under the hood for things like IO and also has functionality written in doge. 

## Importing the standard library:
`#import SL;`

This will tell doge to search the project and binary directory for the doge library file(.dogel) named SL(short for standar library).

## Output
### print
`print("Much wow!");`
Print any type such as strings(newlines are supported now), chars, floats, or ints
### string print
You can also call this to print a string:
`your_wow_string.print();`
## Input
### charsIn
Will using std to get console input as chars.
`chars such_chars = charsIn()`
Most likely should be used like this:
`string much_string_wow = string(charsIn())`

### floatIn
Will take console input and convert it to float.
`float such_float = floatIn();`
Is equivalent to:
`toFloat(charsIn())'`

## Conversions
### toChars
`chars c = toChars(wow)`
Works with ints and floats.

### toFloat
`float f = toFloat(shibe)`
Works with chars.

### toInt
`int i = toInt(so_floating)`
Works with floats.

## Types

### string
`string s = string(foo)`
Can be constructed with a chars, int or float

Has a plus operator.
`string added = foo_string + bar_string;`
`string added = foo_string + my_chars;`
## Utilities
### power
`float f = power(much,wow)`
Wrapper around the c++ pow function.
### concat
`chars combined = concat(such,add)`
Uses c++ to add two of chars type.