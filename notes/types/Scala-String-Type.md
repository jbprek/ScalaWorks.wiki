# Scala Strings

The String type represents “strings” of text, one of the most common core types in any programming language. Scala’s String is built on Java’s String and adds unique features like multiline literals and string interpolation.

## String Equality

Unlike Java, the equals operator (==) checks for true equality, not object reference equality:

## Multiline Strings
```scala
val msg = """ Hello
    | World
    |"""
    
println(msg)    
```

## String Interpolation
```scala
val amount = 10
    
println(s"amount = $amount")    
println(s"amount = $amount, tax = ${amount * .10}")    
```

Alternative using [java.util.Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html)

```scala
val amount = 10
    
println(f"amount = $amount, tax = ${amount * .10}%.2f")    
```

## Regular Expressions

Based on Java's [java.util.regex.Pattern](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)

### String type supports a number of built-in RE operations

1. matches
```scala
"big brown fox".matches(".*brown.*")
``` 
2. replaceAll
```scala
"milk, tea, muck" replaceAll ("m[^ ]+k", "coffee")
``` 
3. replaceFirst
```scala
"milk, tea, muck" replaceFirst ("m[^ ]+k", "coffee")
``` 

### Capturing values with Regular expression

```scala
val input = "Paid: 12500, Stock:IVP, num: 33"
val pattern = """Paid: (\d+)\\$, Stock:([A-Z]{3,4}), num: (\d+)""".r
val pattern(amount,stock,num) = input
println(s"Amount: $amount USD, Code:$stock, pieces:$num")
``` 