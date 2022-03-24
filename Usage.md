## Add assets to your page
Download the [latest package](https://github.com/thednp/color-picker/archive/master.zip). unpack and inspect the contents. You need to copy the `color-picker.js` and `color-picker.css` or their minified variations to your app `assets` folders as follows.

Link the required CSS in your document `<head>` tag
```html
<link href="../assets/css/color-picker.css" rel="stylesheet">
```

Link the required JavaScript in your document `<body>` tag, though it should work in the `<head>` as well
```html
<script src="../assets/js/color-picker.js"></script>
```

## Initialize your designated targets
Initiate the function for your elements at the end of your `<body>` tag
```javascript
<script>
var myPicker = new ColorPicker('input.selector');
</script>
```

## Initialize multiple targets
To use the DATA-API, you need to provide the `data-function="color-picker"` attribute to your target `<input>`, like so:
```html
<div class="color-picker">
  <input class="color-preview" data-function="color-picker" data-format="rgb">
</div>
```
Then initialize all `<input>` targets that match this selector:
```js
const { init, selector } = ColorPicker;
[...document.querySelectorAll(selector)].forEach(init);
```

## The CustomElement
Alternatively you can use the custom Element, in this case the `data-function="color-picker"` attribute is no longer needed:
```html
<label for="myPicker">Primary Color</label>
<color-picker data-format="rgb">
  <input class="color-preview btn-appearance" id="myPicker">
</color-picker>
```

Check the [the demo](http://thednp.github.io/color-picker/) for more markup examples.