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

### Example
```scala
val amount = {
  val net = 100
  profit = 0.1
  
  Math.round(net * (1 + profit),2)
}
```