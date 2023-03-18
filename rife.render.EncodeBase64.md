Encodes a template value to [Base64](https://en.wikipedia.org/wiki/Base64).

## Usage

```plain
<!--v render:rife.render.EncodeBase64:valueId/-->
{{v render:rife.render.EncodeBase64:valueId/}}
```

## Sample

Template

```html
Plain: <!--v sample/--><br>
Encoded: <!--v render:rife.render.EncodeBase64:sample/-->
```

Code

```java
template.setValue("sample", "The quick brown fox jumps over the lazy dog");
```

Output

```html
Plain: The quick brown fox jumps over the lazy dog<br>
Encoded: VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIHRoZSBsYXp5IGRvZw==
```

