# Scala Tuples

A tuple is an ordered container of two or more values.
Accessing is index based starting with 1.

## Examples

-  Create a tuple
```scala
val info = ( 1, "Mary", true)
```

- Create a tuple using '->' operator
```scala
val entry = 1 -> "Mary"
```

- Accessing tuple values
- ```scala
println(info)
println(info._1)
println(info._2)
println(info._3)
println(info._1, info._2, info._3)
```