Encodes a template value to JavaScript/ECMAScript.

## Usage

```plain
<!--v render:rife.render.EncodeJs:valueId/-->
{{v render:rife.render.EncodeJs:valueId/}}
```

## Sample

Template

```js
alert("{{v render:rife.reader.EncodeJs:alert/}}");
```

Code

```java
template.setAttribute("alert", "It's alright! Everything is /OK/!");
```

Output

```js
alert("It\'s alright! Everything is \/OK\/!");
```
