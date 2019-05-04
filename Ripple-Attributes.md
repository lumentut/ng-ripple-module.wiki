Attributes: `light`, `centered-ripple`, `fixed-ripple`, `immediate-event`<br><br>
### `light`
By default, the module is shipped out with `dark` ripple effect. If you need a light/white ripple effect, just use `light` attribute.<br>
<br>
**Note:** You can change the default ripple & background color with [Custom Configs](https://github.com/yohaneslumentut/ng-ripple-module/wiki/Ripple-Custom-Configuration) whether at your `@NgModule` or `@Component`.
```html
  <button ripple light ...>...</button>
```

### `centered-ripple`
This attribute is used to make your ripple effect start from the center of your touched/clicked element.
```html
  <a navlink="/next-page" ripple centered-ripple ...> ... </a>
```

### `fixed-ripple`
For some reason, you need a fixed ripple effect, let's say for a scrollable list item element. In this case, `fixed-ripple` attribute will help you a lot.
```html
  <ul ...>
    <li ripple fixed-ripple ...> ... </li>
    ...
  </ul>
```
### `immediate-event`
In order to set the event emitted with no delay after `pointerup` or `touchend` or `mouseup`, please use `immediate-event` attribute.
```html
  <ul ...>
    <li ripple immediate-event ...> ... </li>
    ...
  </ul>
```
<br>