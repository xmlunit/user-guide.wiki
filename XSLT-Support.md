# Simplified XSLT Transformations

The `org.xmlunit.transform` package or `Org.XmlUnit.Transform`
namespace contain a `Transformation` class that tries to hide away the
complexity of `javax.xml.transform` (and to a lesser degree of
`System.Xml.Xsl`).

It's main purpose inside of XMLUnit is to make testing XSLT
stylesheets easier.

Something like

```java
Source control = ...
Source test = Input.byTransforming(someInputDocument)
    .withStylesheet(sourceOfStylesheet).build();

assertThat(test, CompareMatcher.isIdenticalTo(control));
```

or

```csharp
ISource control = ...
ISource test = Input.ByTransforming(someInputDocument)
    .WithStylesheet(sourceOfStylesheet).Build();

Assert.That(test, CompareConstraint.IsIdenticalTo(control));
```

can be used to easily assert that applying a certain stylesheet to a
given source document yields an expected result.

The `Transformation` class expects a stylesheet and source and provides
methods to transform to a TraX `Result` or .NET `Stream` with
convenience methods for transforming to a string or DOM document. It
also provides access to some features of the underlying
implementation.

## Transformation Builder

`Transform` in the builder package/namespace provides a fluent API on
top of the `Transformation` class. A transformation of a file to a
different file could be written as

```java
StreamResult r = new StreamResult(new File(TARGET));
Transform
    .source(Input.fromFile(SOURCE).build())
    .withStylesheet(Input.fromFile(STYLESHEET).build())
    .build()
    .to(r);
```

or

```csharp
using (FileStream fs = new FileStream(SOURCE, FileMode.OpenOrCreate, FileAccess.Write)) {
    Transform
        .Source(Input.FromFile(SOURCE).Build())
        .WithStylesheet(Input.FromFile(STYLESHEET).Build())
        .Build()
        .To(fs);
}
```

## XXE Prevention

Whenever you parse XML there is the danger of being vulnerable to [XML
External Entity
Processing](https://www.owasp.org/index.php/XML_External_Entity_(XXE)_Processing) -
XXE for short.

## XMLUnit for Java

The default `Transformer` used internally has not been configured to
prevent XXE as Java's default is not safe. Starting with XMLUnit for
Java 2.6.0 the `Transformer` is configured to not load external DTDs
or entities.

This means if you want to protect yourself against XXE and you use a
version of XMLUnit prior to 2.6.0 you have to explicitly set a
`TransformerFactory` that is configured properly. Likewise if you rely
on DTD loading or expansion of external entities you must provide an
explicit `TransformerFactory` when using XMLUnit 2.6.0 or later.

## XMLUnit.NET

According to [OWASP's XXE Prevention Cheat
Cheet](https://www.owasp.org/index.php/XML_External_Entity_(XXE)_Prevention_Cheat_Sheet#.NET)
the transformation's default settings should be safe.
