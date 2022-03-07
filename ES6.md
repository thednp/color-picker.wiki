Initialize a certain input:
```javascript
import ColorPicker from '@thednp/color-picker';

const myPicker = new ColorPicker('#myPicker');
```

Make use of the built in `Color` class:
```javascript
import Color from '@thednp/color-picker/src/js/color';

const myColor = new Color('#069', { format: 'hsl' });

// do some stuff
const myHSLColor = new Color(myColor.toHsl());

// export to HSL string
myHSLColor.toHslString();
```