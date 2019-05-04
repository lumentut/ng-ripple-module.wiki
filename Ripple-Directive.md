### Directive
Selector: `ripple`<br><br>
This module provides you a single `ripple` directive selector by which you can attach ripple effects easily into your application's selected `HTMLElement` tag. You can freely decorate the shape, the color or the other style properties of your element by using your style sheet. <br>
The directive provides you a customizable `background` layer for your element active state and inserts `activate` class at the host tag during ripple-effect event. You can combine ripple without `background` and `activate` class if you choose to animate active state using css.
<br>
<br>
Ripple effect mostly implemented on button element and sometimes at card or even on list item element. You can use the `ripple` attribute directive to generate ripple effect on your application element as you desired.<br>

Example: <br>
```html
  <button ripple ....></button>
```
```html
  <a navlink="/home" ripple ....></a>
```
<br>

**Note:** To make the ripple directive works properly, you have to make sure the nest element [positioning & dimension](https://github.com/yohaneslumentut/ng-ripple-module/wiki/Ripple-Positioning-&-Dimension)  