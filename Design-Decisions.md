## General

The public API of the core libraries will very similar between the Java and .NET implementations.  At the same time they will use the established idioms of the respective platform.  Interfaces are prefixed by `I` in the .NET version but not the Java version, delegates replace single-method interfaces, properties replace getter/setter pairs and events replace `addXYZListener` methods.

In order to make the implemented algorithms similar, implementation differences between Java's and .NET's XML stacks are hidden behind helper methods in the `org.xmlunit.util` package and the `Org.XmlUnit.Util` namespace.

## Specifying Input

The Java implementation of the validation, XSLT and XPath parts are based on JAXP packages that all use `javax.xml.transform.Source` to specify XML documents or schema definitions.  This makes `Source` the natural choice for an unified input type to all parts of XMLUnit.

For .NET there is no such common type, most of the class library implementations are based on reader abstractions.  `javax.xml.transform.Source` only specifies a getter/setter pair for a system-Id, for .NET `Org.XmlUnit.ISource` extends this with a read-only property for an `XmlReader`.  The `Org.XmlUnit.Input` namespace provides `ISource` implementations similar to the `Source` implementations of the Java class library.

XMLUnit for Java 1.x had a few static properties that controlled how the documents are to be interpreted - whether whitespace or comments are significant.  Rather than repeating a similar design these options are available as decorators for `Source` in XMLUnit 2.x - `CommentLessSource` uses XSLT to strip comments from an arbitrary `(I)Source`, for example.  This way new "interpretations" can be added as new classes without touching the whole library - at the same time they are now available for all parts of XMLUnit, not restricted to comparisons.

## XSLT Convenience Layer

The `Transformation` class in `org.xmlunit.transform` provides a thin layer over TraX or `System.Xml.Xsl` respectively and really only exists to support specifying results of XSLT transformations as inputs.  It is not supposed to be a general purpose XSLT API but will remain tailored to XMLUnit's needs.

## Evaluating XPath Expressions

The `XPathEngine` interface is minimal as it is expected that more advanced features like expecting the outcome to correspond to a certain regular expression can better be implemented by matchers or constraints.  In fact Hamcrest's `StringMatcher` and NUnit's `StringAssert` should be able to go a long way for testing.

### Discussion

Should there be support to evaluate an XPath as qualified name the way XMLUnit for Java's `assertXpathEvaluatesTo` with a `QualifiedName` argument does or is this better implemented in a matcher on top of `selectNodes`?

## Validating Documents and Schemas

The primary target for validation support is XML Schema and it is well covered by JAXP and `System.Xml.Schema`.  Still the API shall be open to be extended to other "schema" languages.  The schema languages are identified by strings rather than enums as string values are needed at least for JAXP anyway and .NET enums are not very convenient if you want to do more than just enumerate a set of values.

The Java version supports DTDs via a validating `SAXParser` and any schema language JAXP supports - this includes Relax NG's XML syntax if all the required libraries are available.  The .NET version supports DTD and the deprecated XDR - at least as long as the .NET Framework version still supports XDR.

### Discussion

Should there be a way to register additional languages and custom validators for them?

## The `DifferenceEngine`

## Fluent Builders