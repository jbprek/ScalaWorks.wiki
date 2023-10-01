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


## Conditionals - Match Expressions

Syntax:
```
<expression> match {
  case <pattern match> => <expression>
  [case...]
}
```

### Match expression simple
#### Example

```scala
val a = 5
val b = 6
val max = a > b match {
  case true => a
  case false => b
}

println(max)

```

# Loops

## Basic For Loop
Syntax: Defining a numeric range
```
<starting integer> [to|until] <ending integer> [by increment]
```

Syntax: Iterating with a basic for loop
```
for (<identifier> <- <iterator>) [yield] [<expression>]
```

#### Example 1 Simple iteration
``` scala
for (x <- 1 to 7) println(s"Day $x:")
```

#### Example 2 Use of  yield
The yield keyword is optional. If it is specified along with an expression, the return value of every expression that gets invoked will be returned as a collection. If it isn’t specified, but the expression is still specified, the expression will be invoked but its return values will not be accessible.

``` scala
val collection = for  (x <- 1 to 7) yield s"Day $x:"
```

#### Example 3 Iterate a collection
``` scala
// Create collection
val days = for  (x <- 1 to 7) yield s"Day $x:"
// Iterate
for (day <- days) print(s"$day ")
```

#### Example 4 Iterator guards
``` scala
// Create collection
val days = for  (x <- 1 to 7) yield s"Day $x:"
// Iterate
for (day <- days) print(s"$day ")
```