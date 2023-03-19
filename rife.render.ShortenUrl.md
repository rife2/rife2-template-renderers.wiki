Shortens a template value using [is./gd](https://is.gd/).

The value must a valid http or https URL.

Based on [isgd-shorten](https://github.com/ethauvin/isgd-shorten).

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
template.setValue("link", "https://example.com/example");
```

Output

```html
<a href="https://is.gd/vTQ9xs">https://example.com/example</a>
```
