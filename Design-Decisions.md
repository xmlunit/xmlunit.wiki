## General

The public API of the core libraries will very similar between the Java and .NET implementations.  At the same time they will use the established idioms of the respective platform.  Interfaces are prefixed by `I` in the .NET version but not the Java version, delegates replace single-method interfaces, properties replace getter/setter pairs and events replace `addXYZListener` methods.

In order to make the implemented algorithms similar, implementation differences between Java's and .NET's XML stacks are hidden behind helper methods in the `org.xmlunit.util` package and the `Org.XmlUnit.Util` namespace.

## Specifying Input

The Java implementation of the validation, XSLT and XPath parts are based on JAXP packages that all use `javax.xml.transform.Source` to specify XML documents or schema definitions.  This makes `Source` the natural choice for an unified input type to all parts of XMLUnit.

For .NET there is no such common type, most of the class library implementations are based on reader abstractions.  `javax.xml.transform.Source` only specifies a getter/setter pair for a system-Id, for .NET `Org.XmlUnit.ISource` extends this with a read-only property for an `XmlReader`.  The `Org.XmlUnit.Input` namespace provides `ISource` implementations similar to the `Source` implementations of the Java class library.

XMLUnit for Java 1.x had a few static properties that controlled how the documents are to be interpreted - whether whitespace or comments are significant.  Rather than repeating a similar design these options are available as decorators for inputs in XMLUnit 2.x - `CommentLessSource` uses XSLT to strip comments from an arbitrary `(I)Source`, for example.  This way new "interpretations" can be added as new classes without touching the whole library - at the same time they are now available for all parts of XMLUnit, not restricted to comparisons.

## XSLT Convenience Layer

The `Transformation` class in `org.xmlunit.transform` provides a thin layer of TraX or `System.Xml.Xsl` respectively and really only exists to support specifying results of XSLT transformations as inputs.  It is not supposed to be a general purpose XSLT API but tailored to XMLUnit's needs.

## Evaluating XPath Expressions

## Validating Documents and Schemas

## The `DifferenceEngine`