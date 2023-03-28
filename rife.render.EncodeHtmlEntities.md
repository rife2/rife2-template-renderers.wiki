Encodes a template value to HTML decimal entities.

## Usage

```plain
<!--v render:rife.render.EncodeHtmlEntities:valueId/-->
{{v render:rife.render.EncodeHtmlEntities:valueId/}}
```

## Sample

Template

```html
<a href="mailto:{{v render:rife.render.EncodeHtmlEntities:email/}}">Email</a>
```

Code

```java
template.setAttribute("email", "john@doe.com");
```

Output

```html
<a href="mailto:&#106;&#111;&#104;&#110;&#64;&#100;&#111;&#101;&#46;&#99;&#111;&#109;">Email</a>
```
