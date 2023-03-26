Encodes a template value to Unicode escape codes.

## Usage

```plain
<!--v render:rife.render.EncodeUnicode:valueId/-->
{{v render:rife.render.EncodeUnicode:valueId/}}
```

## Syntax

Template

```plain
{{v render:rife.render.EncodeUnicode:sample/}}
```

Code

```java
template.setAttribute("sample", "This is a test.")
```

Output

```plain
\u0054\u0068\u0069\u0073\u0020\u0069\u0073\u0020\u0061\u0020\u0074\u0065\u0073\u0074\u002E
```

## Properties

By default, the rendered data is raw, not template encoded. If you need additional encoding, use the `encoding` property.

For example, to encode the rendered data to HTML:

```plain
{{v render:rife.render.EncodeUnicode:valueId}}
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


