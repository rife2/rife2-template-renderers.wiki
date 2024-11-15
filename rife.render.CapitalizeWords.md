Capitalizes words of a template value.

## Usage

```plain
<!--v render:rife.render.CapitalizeWords:valueId/-->
{{v render:rife.render.CapitalizeWords:valueId/}}
```

## Sample

Template

```html
<!--v render:rife.render.CapitalizeWords:text/-->!
```

Code

```java
template.setAttribute("text", "this is a TEST");
```

Output

```plain
This Is A Test
```