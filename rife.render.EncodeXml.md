Encodes a template value to XML.

## Usage

```plain
<!--v render:rife.render.EncodeXml:valueId/-->
{{v render:rife.render.EncodeXml:valueId/}}
```

## Sample

Template

```xml
<text><!--v render:rife.render.EncodeXml:text/--></text>
```

Code

```java
template.setAttribute("text", "There are > 5 & < 10 in the basket.");
```

Output

```xml
<text>There are &gt; 5 &amp; &lt; 10 in the basket</text>
```
