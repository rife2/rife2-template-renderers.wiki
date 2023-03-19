Removes leading and trailing whitespace from a template value.

## Usage

```plain
<!--v render:rife.render.Trim:valueId/-->
{{v render:rife.render.Trim:valueId/}}
```

## Sample

Template

```html
<h1><!--v render:rife.render.Trim:text/--></h1>
```

Code

```java
template.setAttribute("sample", "   Title   ");
```

Output

```html
<h1>Title</h1>
```
