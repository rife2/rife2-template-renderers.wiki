Capitalizes a template value.

## Usage

```plain
<!--v render:rife.render.Capitalize:valueId/-->
{{v render:rife.render.Capitalize:valueId/}}
```

## Sample

```html
Hello <!--v render:rife.render.Capitalize:name/-->!
```

```java
template.setAttribute("name", "john");
```

```plain
Hello John!
```