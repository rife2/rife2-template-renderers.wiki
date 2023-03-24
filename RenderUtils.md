Most of the functionalities of this project's renderers are implemented in the [rife.render.RenderUtils](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html) class.

## Methods

| Method | Description |
|:------|:------------|
|[abbreviate](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#abbreviate(java.lang.String,int,java.lang.String)) | Abbreviates a String to the given length using a replacement marker |
|[beatTime](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#beatTime(java.time.ZonedDateTime)) | Returns the Swatch Internet (.beat) Time for the give date-time |
|[capitalize](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#capitalize(java.lang.String)) | Capitalizes a String |
|[enodeJs](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#encodeJs(java.lang.String)) | Encodes a String to JavaScript/ECMAScript |
|[fetchUrl](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#fetchUrl(java.lang.String,java.lang.String)) | Fetches the content (body) of a URL |
|[formatCreditCard](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#formatCreditCard(java.lang.String)) | Returns the last 4 digits a credit card number. The number must satisfy the Luhn algorithm. Non-digits are stripped from the number |
|[htmlEntities](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#htmlEntities(java.lang.String)) | Converts a text string to HTML decimal entities |
|[mask](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#mask(java.lang.String,java.lang.String,int,boolean)) | Masks characters in a String |
|[normalize](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#normalize(java.lang.String)) | Normalizes a String for inclusion in a URL path |
|[plural](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#plural(long,java.lang.String,java.lang.String)) | Returns the plural form of a word, if count > 1 |
|[qrCode](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#qrCode(java.lang.String,java.lang.String)) | Generates an SVG QR Code from the given String using [goQR.me](https://goqr.me/) |
|[rot13](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#rot13(java.lang.String)) | Translates a String to/from ROT13 |
|[shortenUrl](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#shortenUrl(java.lang.String)) | Shortens a URL using [is.gid](https://is.gd/). The URL string must be a valid http or https URL |
|[swapCase](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#swapCase(java.lang.String)) | Swaps the case of a String |
|[uncapitalize](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#uncapitalize(java.lang.String)) | Uncapitalizes a String |
|[uptime](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#uptime(long,java.util.Properties)) | Returns the formatted server uptime |
|[validateCreditCard](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#validateCreditCard(java.lang.String)) | Validates a credit card number using the Luhn algorithm |

Additional encoding methods are provided directly by the [rife.tools.StringUtils](https://rife2.github.io/rife2/rife/tools/StringUtils.html) class

## Formatters

There are also date/time formatters for popular formats:

| DateTimeFormatter | Description |
|:------------------|:------------|
|[ISO_8601_DATE_FORMATTER](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#ISO_8601_DATE_FORMATTER) | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date formatter | 
|[ISO_8601_FORMATTER](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#ISO_8601_FORMATTER) | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date and time formatter |
|[ISO_8601_TIME_FORMATTER](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#ISO_8601_TIME_FORMATTER) | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) time formatter |
|[ISO_8601_YEAR_FORMATTER](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#ISO_8601_YEAR_FORMATTER) | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) Year formatter |
|[RFC_2822_FORMATTER](https://rife2.github.io/rife2-template-renderers/rife/render/RenderUtils.html#RFC_2822_FORMATTER) | [RFC 2822](https://www.rfc-editor.org/rfc/rfc2822) date and time formatter |