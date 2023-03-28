Return the current date and time in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format.

## Usage

```plain
<!--v render:rife.render.DateTimeIso/-->
{{v render:rife.render.DateTimeIso/}}
```

## Sample

```plain
2023-03-17T22:59:05-07:00
2023-03-18T14:54:46+00:00
```

## Properties

The [time zone ID](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/ZoneId.html) can be specified using the `tz` property. 


For example, to render the current UTC date and time: 


```plain
{{v render:rife.render.DateTimeIso}}
tz=UTC
{{/v}}
```

which would render something like:

```plain
2023-03-18T06:05:36Z
```
