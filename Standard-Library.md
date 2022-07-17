
![mintydoge-minty](https://user-images.githubusercontent.com/72355251/179321802-b691e05b-8d93-4086-8273-064ad7d351b0.gif)


Doge comes with some small standard libraries. The standard library has binding to the c++ standard library under the hood for things like IO and also has functionality written in doge. The standard library is referred to as `SL`.

# Base SL
`#import SL;`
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
## string
`string s = string(foo)`
Can be constructed with a chars, int ,float, or bool.

Has a plus operator.
`string added = foo_string + bar_string;`
`string added = foo_string + my_chars;`

You can access a single character from a string using brackets[].
`string third_letter = m_string[2];`
## Utilities
### power
`float squared = power(wow,2)`
Wrapper around the c++ pow function for floats.
### Random
`float random_float = random();`

Creates a random number between 0 and 1.

Can also use a seed.

`float random_with_seed = random(2);`

# Time
`#import Time`
## Delay
`delay(milliseconds);`

This one is self explanatory.

## getTimeSeconds
`int seconds = getTimeSeconds()`

Gets seconds since last epoch.

## getDate
`string my_date = getDate();`
`getDate().print()`

Gives a textual representation of the current date including time.

# Array
`#import Array`

A wrapper class around dynamic arrays.

## Usage

`use Array as my_new_type_name using whatever_type`

It is a template class.

## Creation
`NumberArray arr = NumberArray(size);`
Constructor takes array size.

## Length
`int length = arr.m_length;`

## Fill
`arr.fill(whatever);`

Copies something into entire array.

## Get
`elem = arr[2];`

## Set
`arr.set(index,value);`

## Lifetime
Array does not construct or destruct anything. It is best to avoid using classes that require complex destruction clean up in arrays.

# Sys
`#import Sys;`

This allows you to call system console commands within doge. Is a binding to c++ `system` function.
`int status = console("my system command");`
`int status = console(string("echo ")+ message);`

