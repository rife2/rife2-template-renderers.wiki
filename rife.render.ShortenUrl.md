Shortens a template value using [is./gd](https://is.gd/).

The value must a valid http or https URL.

## Usage

```plain
<!--v render:rife.render.ShortenUrl:valueId/-->
{{v render:rife.render.ShortenUrl:valueId/}}
```

## Sample

Template

```html
<a href="{{v render:rife.render.ShortenUrl:link/}}"><!--v link/--></a>
```

Code

```java
template.setValue("link", "https://example.com");
```

Output

```html
<a href="https://is.gd/AG3Hwv">https://example.com</a>
```
