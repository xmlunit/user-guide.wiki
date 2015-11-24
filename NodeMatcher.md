| [![Attention](icons/4_attention_red_white_128.png)](http://www.free-pictogram.com/26-09-2010/attention-free-pictogram-com.html) | | XMLUnit 2.x only seen alpha releases so far.<br> This documentation may change until the final release of XMLUnit. |
| ---- | ---- |

A NodeMatcher implementation searches the nodes which should be compared from the list of test- and control- nodes.

# `DefaultNodeMatcher`

The `DefaultNodeMatcher` implementation delegate the decision making for each node to the `ElementSelector` and `NodeTypeMatcher` implementations:

* **ElementSelector:** the implementation is used for all nodes from type `Element`.  
The default implementation always returns true (first element is compared with first, second is compared with second, and so on).
* **NodeTypeMatcher:** this implementation is used to compare all other nodes which are not from type `Element`.  
The default implementation makes sure that a CDATA-Node can be compared with a Text-Node.

# Example:

Control XML:
```xml
<flowers>
	<flower>Roses</flower>
	<flower>Daisy</flower>
	<flower>Crocus</flower>
</flowers>
```

Test XML:
```xml
<flowers>
	<flower>Daisy</flower>
	<flower>Roses</flower>
	<flower>Crocus</flower>
</flowers>
```

Without custom node matcher you will get the Difference "Expected text value 'Roses' but was 'Daisy' ... ".

With a custom `ElementSelectors.byNameAndText` you can accomplish that the right nodes are compared with each others:

```java
String controlXml = "<flowers><flower>Roses</flower><flower>Daisy</flower><flower>Crocus</flower></flowers>";
String testXml = "<flowers><flower>Daisy</flower><flower>Roses</flower><flower>Crocus</flower></flowers>";

Diff myDiff = DiffBuilder.compare(controlXml).withTest(testXml)
        .checkForSimilar() // a different order is always 'similar' not equals.
        .withNodeMatcher(new DefaultNodeMatcher(ElementSelectors.byNameAndText))
        .build();

Assert.assertFalse("XML similar " + myDiff.toString(), myDiff.hasDifferences());
```
