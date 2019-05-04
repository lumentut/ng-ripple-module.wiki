### Global Options
If you not satisfied with the default value of this module, starting from version 0.0.18 this module provided with global configuration options.

Global ripple options can be specified by setting the GLOBAL_RIPPLE_CONFIGS provider.

```ts
...
import { BrowserModule } from '@angular/platform-browser';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { NgRippleModule, RippleConfigs, GLOBAL_RIPPLE_CONFIGS } from 'ng-ripple-module';
...

const configs: RippleConfigs = {
  fixed: ...                      // boolean;
  centered:  ...                  // boolean;
  light:  ...                     // boolean;
  rippleDefaultBgColor:  ...      // string;
  activeDefaultBgColor:  ...      // string;
  rippleLightBgColor:  ...        // string;
  activeLightBgColor:  ...        // string;
  fillTransition:  ...            // string;
  splashTransition:  ...          // string;
  fadeTransition:  ...            // string;
  bgFadeTransition:  ...          // string;
  splashOpacity:  ...             // number;
  tapLimit:  ...                  // number;
  activeClass:  ...               // string;
  eventIncluded:  ...             // boolean; (silent ripple)
  delayEvent:  ...                // boolean;
  delayValue:  ...                // number;
  backgroundIncluded:  ...        // boolean; (no background option)
  dismountingTimeout:  ...        // number; 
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
      {provide: GLOBAL_RIPPLE_CONFIGS, useValue: configs}
   ]
   ...
})
export class MyModule { ... }
```
**Note:** you don't have to reconfig all default values. You can make configuration for several keys only. Example:

```ts
const configs: RippleConfigs = {
  rippleLightBgColor: 'rgba(255,255,255, 0.3)',
  splashOpacity: 0.5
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
      {provide: GLOBAL_RIPPLE_CONFIGS, useValue: configs}
   ]
   ...
})
export class MyModule { ... }
```

You can implement custom configs at Component too. For example implementation of Custom Configs in Ionic 3 Custom Component.

``` ts
import {
  RippleConfigs,
  GLOBAL_RIPPLE_CONFIGS,
} from 'ng-ripple-module';

const configs: RippleConfigs = {
  rippleLightBgColor: 'rgba(255,255,255, 0.3)',
  splashOpacity: 0.5
};

@Component({
  selector: 'back-btn',
  template: `
   <button ripple light
     (rtap)="back($event)"
     (rpressup)="back($event)"
     (rclick)="back($event)"
     >
     <ion-icon name="md-arrow-back"></ion-icon>
   </button>`
  ,
  styles: [
   `:host {
     position: fixed;
     display: block;
     width: 70px;
     height: 70px;
     margin-top: -35px;
     margin-left: -16px;
   }`,
   `:host button {
     color: #fff;
     padding: 0;
     width: inherit;
     height: inherit;
     font-size: 2rem;
     font-weight: bold;
     border-radius: 50%;
     background-color: transparent;
     position: relative;
     overflow: hidden;
   }`
  ],
  providers: [
    {provide: GLOBAL_RIPPLE_CONFIGS, useValue: configs}
  ]
})
export class BackBtnComponent {

  constructor(private navCtrl: NavController){}

  back(event: any) {
    this.navCtrl.pop();
  }
}
```