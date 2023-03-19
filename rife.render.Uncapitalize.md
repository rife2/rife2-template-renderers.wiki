Un-capitalizes a template value.

## Usage

```plain
<!--v render:rife.render.Uncapitalize:valueId/-->
{{v render:rife.render.Uncapitalize:valueId/}}
```

## Sample

Template

```plain
{{v render:rife.render.Uncapitalize:sample/}}
```

Code

```java
template.setAttribute("sample", "The quick brown fox jumps over the lazy dog.");
```

Output

```plain
the quick brown fox jumps over the lazy dog.
```
