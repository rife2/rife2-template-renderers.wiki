Normalizes a template value for inclusion in a URL path.

## Usage

```plain
<!--v render:rife.render.Normalize:valueId/-->
{{v render:rife.render.Normalize:valueId/}}
```

## Sample

Template

```html
<a href="https://example.com/news/20230106/{{v render:rife.render.Normalize:title/}}"><!--v title/--></a>
```

Code

```java
template.setValue("title", "News for January 6, 2023 (Paris)");
```

Output

```html
<a href="https://example.com/news/20230106/news-for-january-6-2023-paris">News for January 6, 2023 (Paris)</a>
```
