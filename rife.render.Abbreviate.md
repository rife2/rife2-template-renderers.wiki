Abbreviate a template value with ellipses.

## Usage

```plain
<!--v render:rife.render.Abbreviate:valueId/-->
{{v render:rife.render.Abbreviate:valueId/}}
```

## Sample

Template

```html
<!--v render:rife.render.Abbreviate:sample-->
max=12
<!--/v-->
```

Code

```java
template.setAttribute("sample", "This is a test.");
```

Output
```
This is a t...
```

## Properties

You can also change the replacement marker as follows:

```html
<!--v render:rife.render.Abbreviate:sample-->
mark=…
max=10
<!--/v-->
```

which would output:

```html
This is a…
```

