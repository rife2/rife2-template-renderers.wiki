Translates a template value to/from [ROT13](https://en.wikipedia.org/wiki/ROT13).

## Usage

```plain
<!--v render:rife.render.Rot13:valueId/-->
{{v render:rife.render.Rot13:valueId/}}
```

## Sample

Template

```plain
Plain: {{v sample/}}
ROT13: {{v render:rife.render.Rot13:sample/}}
```

Code

```java
template.setValue("sample", "This is a test".);
```

Output:

```plain
Plain: This is a test.
ROT13: Guvf vf n grfg.
