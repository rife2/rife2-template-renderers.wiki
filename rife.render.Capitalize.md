Capitalizes a template value.

## Usage

```plain
<!--v render:rife.render.Capitalize:valueId/-->
{{v render:rife.render.Capitalize:valueId/}}
```

## Sample

Template

```html
Hello <!--v render:rife.render.Capitalize:name/-->!
```

Code

```java
template.setAttribute("name", "john");
```

Output

```plain
Hello John!
```