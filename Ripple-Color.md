Inputs: `rippleBgColor & activeBgColor`
<br><br>
There are two ways in case you need a custom ripple effect color:<br>
1. Component Input
2. Custom Configs 

### `Component Input`
You can make a custom ripple effect using `rippleBgColor` and/or `activeBgColor` component input.
```html
  <button ... ripple 
    rippleBgColor={{ your_desired_ripple_bg_color }}
    activeBgColor={{ your_desired_active_bg_color }}>
    ...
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