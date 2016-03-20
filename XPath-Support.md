# Obtaining the Results of an XPath Query

The `(I)XPathEngine` interface inside the `xpath/XPath`
package/namespace provides two pairs of methods that apply an XPath
expression to a piece of XML and return the result as a string or
collection of DOM nodes.

The first pair expects the "piece of XML" to be provided as
`(I)Source` like
[most other code in XMLUnit](Providing-Input-to-XMLUnit) as well, the
second pair directly works on DOM nodes. Initially only the
`Source`-arg versions existed, but the underlying implementations can
work efficiently on nodes directly, so the overloads have been added.

For Java as well as .NET only a single implementation of the
`XPathEngine` interface exists - they use `javax.xml.xpath` and
`System.Xml.XPath` under the covers directly. In the Java case all
checked exceptions will be
[transformed to runtime exceptions](Exceptions).

In order to use namespace prefixes inside the XPath expressions you
need to provide a [NamespaceContext](NamespaceContext).

## Examples:

Selecting nodes:

```java
Iterable<Node> i = new JAXPXPathEngine().selectNodes("//li", source);
assertNotNull(i);
int count = 0;
for (Iterator<Node> it = i.iterator(); it.hasNext(); ) {
    count++;
    assertEquals("li", it.next().getNodeName());
}
assertEquals(4, count);
```

in Java. For .NET it would be

```csharp
IEnumerable<XmlNode> i = new XPathEngine().SelectNodes("//li", source);
Assert.IsNotNull(i);
int count = 0;
foreach (XmlNode n in i) {
    count++;
    Assert.AreEqual("li", n.Name);
}
Assert.AreEqual(4, count);
```

Evaluating an XPath to a string:

```java
assertEquals("Don't blame it on the...",
             new JAXPXPathEngine().evaluate("//title", source));
```

in Java. For .NET it would be

```csharp
Assert.AreEqual("Don't blame it on the...",
                new XPathEngine().Evaluate("//title", source));
```


## HasXPathMatcher / HasXPathConstraint

XMLUnit for Java provides a Hamcrest macher named `HasXPathMatcher` and XMLUnit.NET NUnit
(2.x and 3.x) constraints `HasXPathConstraint` that 
can be used to verify if a XPath expression corresponds to at least one
element in the provided XML input.

The Java Hamcrest matcher can be used in the following manner : 

```java
import static org.xmlunit.matchers.HasXPathMatcher.hasXPath;
import static org.hamcrest.core.IsNot.not;

...

final String xml = "<a><b attr=\"abc\"></b></a>";
assertThat(xml, hasXPath("//a/b/@attr"));
assertThat(xml, not(hasXPath("//a/b/c")));
   
```

The corresponding .NET code would be

```csharp
string xml = "<a><b attr=\"abc\"></b></a>";
Assert.That(xml, HasXpathConstraint.HasXPath("//a/b/@attr"));
Assert.That(xml, !HasXpathConstraint.HasXPath("//a/b/c"));
```

The matcher and constraints also provide XML NamespaceContext support using the `withNamespaceContext` method : 

```java
import static org.xmlunit.matchers.HasXPathMatcher.hasXPath;

...

String xml = "<?xml version=\"1.0\" encoding=\"UTF-8\"?>" +
    "<feed xmlns=\"http://www.w3.org/2005/Atom\">" +
    "   <title>title</title>" +
    "   <entry>" +
    "       <title>title1</title>" +
    "       <id>id1</id>" +
    "   </entry>" +
    "</feed>";

HashMap<String, String> prefix2Uri = new HashMap<String, String>();
prefix2Uri.put("atom", "http://www.w3.org/2005/Atom");
assertThat(xmlRootElement,
    hasXPath("//atom:feed/atom:entry/atom:id").withNamespaceContext(prefix2Uri));
```

## EvaluateXPathMatcher / EvaluateXPathConstraint

XMLUnit for Java provides  a Hamcrest macher named `EvaluateXPathMatcher`
and XMLUnit.NET NUnit (2.x and 3.x) constraints `EvaluateXPathConstraint` that  
can be used to verify if the evaluation of the provided XPath expression
corresponds to the value matcher specified for the provided input XML object.

The Java Hamcrest matcher can be used in the following manner : 

```java
import static org.xmlunit.matchers.EvaluateXPathMatcher.hasXPath;
import static org.hamcrest.CoreMatchers.equalTo;

...
  
final String xml = "<a><b attr=\"abc\"></b></a>";  
assertThat(xml, hasXPath("//a/b/@attr", equalTo("abc")));
assertThat(xml, hasXPath("count(//a/b/c)", equalTo("0")));
```

The corresponding .NET code would be

```csharp
string xml = "<a><b attr=\"abc\"></b></a>";  
Assert.That(xml, EvaluateXPathConstraint.HasXPath("//a/b/@attr", Is.EqualTo("abc")));
Assert.That(xml, EvaluateXPathConstraint.HasXPath("count(//a/b/c)", Is.EqualTo("0")));
```

The matcher and constraints also provide XML NamespaceContext support using the `withNamespaceContext` method : 

```java
import static org.xmlunit.matchers.EvaluateXPathMatcher.hasXPath;

String xml = "<?xml version=\"1.0\" encoding=\"UTF-8\"?>" +
    "<feed xmlns=\"http://www.w3.org/2005/Atom\">" +
    "   <title>title</title>" +
    "   <entry>" +
    "       <title>title1</title>" +
    "       <id>id1</id>" +
    "   </entry>" +
    "</feed>";

HashMap<String, String> prefix2Uri = new HashMap<String, String>();
prefix2Uri.put("atom", "http://www.w3.org/2005/Atom");
assertThat(xmlRootElement,
    hasXPath("//atom:feed/atom:entry/atom:id/text()", equalTo("id1"))
    .withNamespaceContext(prefix2Uri));
``` 