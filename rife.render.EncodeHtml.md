Encodes a template value to HTML.

## Usage

```plain
<!--v render:rife.render.EncodeHtml:valueId/-->
{{v render:rife.render.EncodeHtml:valueId/}}
```

## Sample

Template

```html
<p><!--v render:rife.render.EncodeHtml:text/--></p>
```

Code

```java
template.setAttribute("text", "There are > 5 & < 10 in the basket.");
```

Output

```html
<p>There are &gt; 5 &amp; &lt; 10 in the basket</p>
```
