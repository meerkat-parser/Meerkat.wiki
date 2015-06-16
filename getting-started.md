## An expression grammar

The process of building a parser usually starts by designing a semantic model. To build a parser for expression
an expression grammar, we start by defining an Algebraic Data Type (ADT) which are represented by Scala case classes.

```scala
sealed trait E

case class Add(l: E, r: E) extends E
case class Mul(l: E, r: E) extends E
case class Sub(l: E, r: E) extends E
case class Div(l: E, r: E) extends E
case class Neg(l: E)       extends E
case class Pow(l: E, r: E) extends E
case class Num(n: Int)     extends E
```