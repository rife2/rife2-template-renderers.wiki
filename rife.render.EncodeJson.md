Encodes a template value to JSON.

## Usage

```plain
<!--v render:rife.render.EncodeJson:valueId/-->
{{v render:rife.render.EncodeJson:valueId/}}
```

## Sample

Template

```json
{
    "sample": "{{v render:rife.render.EncodeJson:sample/}}"
}
```

Code

```java
template.setAttribute("sample", "This is a \"•test\"");
```

Output

```json
{
    "sample": "This is a \"\u2022test\""
}
```