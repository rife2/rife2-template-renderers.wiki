Convert a template value to uppercase.

## Usage

```plain
<!--v render:rife.render.Uppercase:valueId/-->
{{v render:rife.render.Uppercase:valueId/}}
```

## Sample

Template

```plain
{{v render:rife.render.Uppercase:sample/}}
```

Code

```java
template.setAttribute("sample", "chapter & verse");
```

Output

```plain
CHAPTER & VERSE
```
