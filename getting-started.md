## An expression grammar

As a first step in building a parser for an expression grammar, we start by defining an Algebraic Data Type (ADT), represented by the following Scala case classes:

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

As can be seen, the trait `E` defines an expression and each case class defines a constructor, representing an
operation on the expressions. For example `Add` represents addition. 

A central philosophy in Meerkat parsers is that the user thinks in terms of the semantic model, rather than a
specific parsing technology when writing a parser. This means that the grammar should be close the ADT we defined.

```ebnf
E ::= E '+' E
    | E '*' E
    | E '-' E
    | E '/' E
    | '-' E
    | E '^' E
    | Int
```




