Encodes a template value to [Base64](https://en.wikipedia.org/wiki/Base64).

## Usage

```plain
<!--v render:rife.render.EncodeBase64:valueId/-->
{{v render:rife.render.EncodeBase64:valueId/}}
```

## Sample

```html
Encoded: <!--v render:rife.render.EncodeBase64:sample/-->
```

```java
template.setAttribute("sample", "The quick brown fox jumps over the lazy dog");
```

```plain
Encoded: VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIHRoZSBsYXp5IGRvZw==
```

