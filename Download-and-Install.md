To build the Meerkat library we have currently the following options:

### From source
Currently the only way to use the Meerkat library is to build it from the source.
You need to first install [SBT](http://www.scala-sbt.org/). To build the Meerkat library,
clone the repository, and run `sbt package`.

### Binary
A pre-built binary file is available [here](https://github.com/Anastassija/Meerkat/blob/master/meerkat_2.11-0.1.0.jar). Note that Meerkat parsers rely on the [DSInfo](https://bitbucket.org/inkytonik/dsinfo/) library,
which should be in the class path.
In the near future we plan to publish the library in Maven Central so that
you can use it in your SBT definition.