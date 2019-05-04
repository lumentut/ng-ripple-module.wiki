Inputs: `fillTransition`, `splashTransition`,`fadeTransition`,`bgFadeTransition`
<br><br>
The Ripple effect highly depends on transition/timing. Different time selection/transition will provide you different ripple effect too. This module provides you default transitions/timing but you can make experiments as you like. The `transition-duration` in milliseconds string `e.g 750ms` is a time required by the ripple core from its current scale until it reaches its full scale `scale(1)`. The `transition-timing-function` string is the ripple easing behaviour during `transition-duration`.<br><br>
### `fillTransition` 
The string input is an input of ripple fill-in effect which consists of a `transition-duration` value. It is highly recommended not to use `transition-timing-function` on a draggable ripple.
```html
  <button ripple fillTransition="750ms linear"....></button>
```
### `splashTransition`
This is a ripple splash effect input. The value must contain of both `transition-duration` and `transition-timing-function` sequentially.
```html
   <button ripple splashTransition="150ms cubic-bezier(0.2,0.05,0.2,1)" ...></button>
```
### `fadeTransition`
This is for ripple both fadeout and fadein transition in a `transition-duration` value.
```html
   <button ripple fadeTransition="90ms linear" ...></button>
```
### `bgFadeTransition`
This is for baground both fadeout and fadein transition in a `transition-duration` value.
```html
   <button ripple bgFadeTransition="90ms ease-in" ...></button>
```
 Example:
```html
  <button ripple light fixed-ripple
    fillTransition="1000ms"
    splashTransition="120ms cubic-bezier(0.4, 0.0, 0.2, 1)"
    fadeTransition="90ms"
    bgFadeTransition="150ms">
    ...
  </button>

```
Note: This website [http://cubic-bezier.com/](http://cubic-bezier.com/) is a great tool to visualize and make experiments of `transition-timing-function`.<br>