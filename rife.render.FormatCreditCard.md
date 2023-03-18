Formats a template credit card number value to the last 4 digits.

The number must satisfy the [Luhn algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm). Non-digits are stripped from the number.

## Usage

```plain
<!--v render:rife.render.FormatCreditCard:valueId/-->
{{v render:rife.render.FormatCreditCard:valueId/}}
```

## Sample

Template

```html
Credit card ending in <!--v render:rife.render.FormatCreditCard:ccnumber/-->
```

Code

```java
template.setAttribute("ccnumber","5130-3899-9169-8324");
```

Output

```
Credit card ending in 8324
```
