Inputs: `rippleBgColor`, `activeBgColor`
<br>

There are two ways available in case you need a custom ripple effect color:<br>
1. Component Input
2. Custom Configs 

### `Component Input`
You can make a custom ripple effect using `rippleBgColor` / `activeBgColor` component input. The `rippleBgColor` input is a background-color input of `ripple-core` element and the `activeBgColor` input is the input of `ripple-bg` element.
```html
  <button ... ripple 
    ...
    rippleBgColor={{ your_desired_ripple_bg_color }}
    activeBgColor={{ your_desired_active_bg_color }}
    ...>
  </button>
```
<br>

### `Custom Configs`
If you intend to make the color apply into all of your app's component, you can use custom configs as follow:

```ts
...
import { BrowserModule } from '@angular/platform-browser';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { NgRippleModule, RippleConfigs, GLOBAL_RIPPLE_CONFIGS } from 'ng-ripple-module';
...

const myCustomColor: RippleConfigs = {
  ...
  rippleDefaultBgColor: ...,     // string
  activeDefaultBgColor: ...,     // string
  rippleLightBgColor: ...,       // string
  activeLightBgColor: ...,       // string
  ...
};

...

@NgModule({
   ...
   imports: [
      ...
      BrowserModule,
      BrowserAnimationsModule,
      NgRippleModule
      ...
   ],
   providers: [
      ...
      {provide: GLOBAL_RIPPLE_CONFIGS, useValue: myCustomColor}
   ]
   ...
})
export class MyModule { ... }
```
The `rippleDefaultBgColor` and `activeDefaultBgColor` is used for setting default background color of all `ripple-core` and `ripple-bg` element in your app. The light color of `light` attribute is determined by 
  `rippleLightBgColor` and `activeLightBgColor`.