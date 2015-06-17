We use some small examples to show how you can start using Meerkat parsers. Check the 
[Download and Install](https://github.com/Anastassija/Meerkat/wiki/download-and-install) page to get the necessary libraries. You can use a text editor such as [Sublime Text](http://www.sublimetext.com/3) or an IDE such as
[Scala IDE](http://scala-ide.org/) or [IntelliJ IDEA](https://www.jetbrains.com/idea/features/scala.html) to run these examples.

### Imports
The first step is to create a Scala Object and add the necessary imports:

```scala
import org.meerkat.Syntax._
import org.meerkat.parsers._
import Parsers._

object MeerkatExample {
  // Parser definitions come here
}
```

### Balancing parenthesis
As the first example, let's write a parser that recognizes balanced parenthesis.

This is AWESOME! Bring on the kittens.
