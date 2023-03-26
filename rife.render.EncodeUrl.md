URL-encodes a template value.

## Usage

```plain
<!--v render:rife.render.EncodeUrl:valueId/-->
{{v render:rife.render.EncodeUrl:valueId/}}
```

## Syntax

Template

```html
<a href="https://example.com/search?q={{v render:rife.render.EncodeUrl:query/}}"><!--v query/--></a>
```

Code

```java
template.setValue("query", "books & movies");
```

Output

```html
<a href="https://example.com/search?q=books%20%26%20movies">books &amp; movies</a>
```

## Properties

By default, the rendered data is raw, not template encoded. If you need additional encoding, use the `encoding` property.

For example, to encode the rendered data to HTML:

```plain
{{v render:rife.render.EncodeUrl:valueId}}
encoding=html
{{/v}}
```

The supported additional encoding types are:

- `html`
- `js`
- `json`
- `unicode`
- `url`
- `xml`

