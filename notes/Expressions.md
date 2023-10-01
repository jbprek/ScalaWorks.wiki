# Expressions

An expression is a single unit of code that returns a value.


## Defining Values and Variables with Expressions

### Syntax
```
val <identifier>[: <type>] = <expression>
var <identifier>[: <type>] = <expression>
```

## Expression Blocks

An expression has its own scope, and may contain values and variables local to the expression block

### Examples

```scala
val amount = 
{
  val net = 200;
  val profit = 0.1 
  net * (1 + profit) 
}
```

## Conditionals - IF .. Else

### Examples

```scala
val a = 5
val positive = {
  if ( a >= 0)  
    true
  else
    false
}

println(s"a $a is ${if (positive) "positive" else "negative"}")
```


## Conditionals - IF .. Else

### Examples

```scala
val a = 5
val positive = {
  if ( a >= 0)  
    true
  else
    false
}

println(s"a $a is ${if (positive) "positive" else "negative"}")
```
