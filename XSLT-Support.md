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

XMLUnit assumes it is only ever used on trusted inputs, so it allows all
XXE protection mechanisms to be turned off. Most of the time it strives to provide
secure defaults, but in the end it is the responsibility of the code using XMLUnit
to ensure things are configured securely.

### XMLUnit for Java

The default `Transformer` used internally has not been configured to
prevent XXE as Java's default is not safe. Starting with XMLUnit for
Java 2.6.0 the `Transformer` is configured to not load external DTDs
or entities.

This means if you want to protect yourself against XXE and you use a
version of XMLUnit prior to 2.6.0 you have to explicitly set a
`TransformerFactory` that is configured properly. Likewise if you rely
on DTD loading or expansion of external entities you must provide an
explicit `TransformerFactory` when using XMLUnit 2.6.0 or later.

### XMLUnit.NET

According to [OWASP's XXE Prevention Cheat
Cheet](https://www.owasp.org/index.php/XML_External_Entity_(XXE)_Prevention_Cheat_Sheet#.NET)
the transformation's default settings should be safe.

## Extension Functions

[Extension
functions](https://www.w3.org/TR/xslt20/#extension-functions) are a
way to add new functions to the XPath expressions that can be used in
XSLT. These functions can invoke user provided code while executing
a transformation.

If you are running transformations using untrusted stylesheets
extension functions defined within could be executed - with sone XSLT
processors it is even possible to define the functions inline using a
scripting language.

XMLUnit assumes it is only ever used on trusted inputs, so it allows all
extension functions to be turned on. Most of the time it strives to provide
secure defaults, but in the end it is the responsibility of the code using XMLUnit
to ensure things are configured securely.

### XMLUnit for Java

JAXP's `TransformerFactory` by default allowed the execution of
extension functions on Java versions prior to Java 24 - and so did the default `Transformer` used
internally prior to XMLUnit for Java 2.10.0 - this is tracked as
[CVE-2024-31573](https://github.com/xmlunit/xmlunit/security/advisories/GHSA-chfm-68vv-pvw5). Starting
with 2.10.0 the default has been changed to disable extension
functions.

This means if you want to protect yourself against extension functions
and you use a version of XMLUnit prior to 2.10.0 you have to
explicitly set a `TransformerFactory` that is configured
properly. Likewise if you rely on extension functions you must provide
an explicit `TransformerFactory` when using XMLUnit 2.10.0 or later.

Please see [JAXP Security
Guide](https://docs.oracle.com/en/java/javase/21/security/java-api-xml-processing-jaxp-security-guide.html#GUID-E345AA09-801E-4B95-B83D-7F0C452538AA)
for details.

Please note the way extensions functions can be disabled depend on transformer
being used - and on the version of Java when using the JDK's default transformer.
It is possible the transformer allows the use of extension functions even if you tell
the `TransformerFactory` to disable them. You better very this yourself. Enabling secure
processing on the `TranformerFactory` may be your only option then.

### XMLUnit.NET

XMLUnit.NET uses `XslCompiledTransform` internally.

This either allows extensions via a programmatic API or scripting via
the `msxsl:script` extension element. By default suppor for
`msxsl:script` is disabled - and it cannot be enabled on .NET Core or
.NET 5 and later.

XMLUnit.NET doesn't add any extensions by default, nor does it enable
`msxsl:script` scripts, so XSLT extensions are not enabled by default.
