# [RIFE2](https://rife2.com/) Template Renderers

## Usage in Templates

In RIFE2, template [value renderers](https://github.com/rife2/rife2/wiki/Value-Renderers) are used as follows:

```plain
<!--v render:rife.render.RendererName/-->
```

or

```plain
{{v render:rife.render.RendererName/}}
```

To specify the value or attribute ID when applicable, use:

```plain
<!--v render:rife.render.RendererName:valueId/-->
{{v render:rife.render.RendererName:valueId/}}
```

For example, to capitalize a template `foo` value:

```plain
<!--v render:rife.render.Capitalize:foo/-->
{{v render.rife.render.Capitalize:foo/}}
```

## Properties

Additionally, some renderers can be configured with Java-style properties.

For example, to display the current date time in UTC using the ISO 8601 format:

```plain
<!--v render:rife.render.DateTimeIso-->
tz=UTC
<!--/v-->
```

or

```plain
{{v render:rife.render.DateTimeIso}}
tz=UTC
{{/v}}
```

For a more in-depth look at value renderers, please read the [full documentation](https://github.com/rife2/rife2/wiki/Value-Renderers).
