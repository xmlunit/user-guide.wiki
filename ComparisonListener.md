| [![Attention](icons/4_attention_red_white_128.png)](http://www.free-pictogram.com/26-09-2010/attention-free-pictogram-com.html) | | XMLUnit 2.x only seen alpha releases so far.<br> This documentation may change until the final release of XMLUnit. |
| ---- | ---- |

With the `ComparisonListener` you can listen to all nodes which where compared with each others:

The are two arguments you can listen to:

```java
void comparisonPerformed(
	Comparison comparison, // [1]
	ComparisonResult outcome // [2]
);
```

1. **Comparison**:  
	The `Comparison` argument contains the control- and test- `Detail`s which
	will be compared with each others and the `ComparisonType`.
2. **ComparisonResult**:  
	This enum contains the outcome of the comparison: EQUAL, SIMILAR or DIFFERENT
