Converts a template value to lowercase.

## Usage

```plain
<!--v render:rife.render.Lowercase:valueId/-->
{{v render:rife.render.Lowercase:valueId/}}
```

## Sample

Template

```plain
{{v render:rife.render.Lowercase:sample/}}
```

Code

```java
template.setAttribute("sample", "CHAPTER & Verse")
```

Output

```plain
chapter & verse
```


