Masks characters of a template value.

## Usage

```plain
<!--v render:rife.render.Mask:valueId/-->
{{v render:rife.render.Mask:valueId/}}
```

## Sample

Template

```html
Credit Card Number: <!--v render:rife.render.Mask:sample/-->
```

Code

```java
template.setAttribute("sample", "374380141731053");
```

Output

```html
Credit Card Number: ***************
```

## Properties

You can customize the formatting using the following properties:

```html
<!--v render:rife.render.Mask:foo-->
mask=•
unmasked=4
fromStart=true
<!--/v-->
```

which from the sample above would output:

```html
Credit Card Number: 3743•••••••••••
```

