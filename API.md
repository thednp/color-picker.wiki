## Color

The **Color** class returns a new `Color` instance and is a fork of the excellent [TinyColor](https://github.com/bgrins/TinyColor) optimized for **ColorPicker**. It inherits the powerful TinyColor permissive regular expressions as well as a small new utility to convert web safe colors to hexadecimal format.

**Usage**
```js
import Color from "@thednp/color-picker/src/js/color";

const myHEXColor = new Color('red', 'hex');
const myRGBColor = new Color('hsv 120 80 50', 'rgb');
const myHSLColor = new Color('069', 'hsl');
```

### Color.constructor()
**Description**

Creates a new `Color` instance and returns it. 

**Parameters**
* *input*: `HTMLInputElement` | `HTMLElement`,
* *format*: string | `hex` | `rgb` | `rgba` | `hsl` | `hsla`

**Returns** - a new `Color` instance.

### Color.get.isValid
**Description**

Checks if the current input value is a valid colour.

**Returns** - `boolean`

### Color.get.isDark
**Description**

Checks if the current input value is a dark colour, useful when you want to determine the right text colour over the background colour.

**Returns** - `boolean`

### Color.get.luminance
**Description**

Returns the [perceived luminance](see http://www.w3.org/TR/2008/REC-WCAG20-20081211/#relativeluminancedef) of a color, in the 0-1 range.

**Returns** - `number`

### Color.get.brightness
**Description**

Returns the perceived brightness of a color, in the 0-255 range.

**Returns** - `number`

### Color.toRgb
**Description**

Returns the RGBA colour as a `{r, g, b, a}` object, representing the red, green, blue and alpha components.

**Returns** - object

### Color.toRgbString
**Description**

Returns the RGBA component values concatenated into a CSS valid string in RGB/RGBA format.

**Returns** - `string`

### Color.toHex
**Description**

Returns the hexadecimal value of the current colour.

**Returns** - `string`

### Color.toHexString
**Description**

Returns the hexadecimal value of the current colour as a CSS valid string.

**Returns** - `string`

### Color.toHsv
**Description**

Returns the HSVA color as a `{h, s, v, a}` object, or hue, saturation, brightness value and alpha channel. As browsers don't currently support the HSV colour format, this method is internally used for rendering the `<canvas>` elements of the **ColorPicker**.

**Returns** - `object`

### Color.toHsl
**Description**

Returns the HSLA color as a `{h, s, l, a}` object, representing the hue, saturation, lightness and alpha components.

**Returns** - `object`

### Color.toHslString
**Description**

Returns the HSLA values concatenated into a CSS valid string value in HSL/HSLA format.

**Returns** - `string`

### Color.setAlpha
**Description**

Sets the alpha value of the current colour.

**Parameters**
* *alpha*: `number` a new alpha value in the [0-1] range.

**Returns** - the current `Color` instance

### Color.saturate
**Description**

Saturate the colour with a given amount.

**Parameters**
* *amount*: `number` a new alpha value in the [0-100] range.

**Returns** - a new `Color` instance

### Color.desaturate
**Description**

Desaturate the colour with a given amount.

**Parameters**
* *amount*: `number` a new alpha value in the [0-100] range.

**Returns** - a new `Color` instance

### Color.greyscale
**Description**

Desaturate the colour with the maximum amount.

**Returns** - a new `Color` instance

### Color.toString()
**Description**

Returns the color value in CSS valid string in the format configured on initialization.

**Returns** - `string`