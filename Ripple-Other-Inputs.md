Inputs: `tapLimit`, `splashOpacity`, `activeClass`
<br><br>
### `tapLimit`
This input is used in determining limit of touch device `rtap` event. Touchend action that take place before `tapLimit` will be emitted as `rtap`. If contact between device and pointer still going on beyond `tapLimit` then `rpress` event will be emitted exactly after `tapLimit`and will be followed by `rpressup` event after touchend take place.<br>
```html
  <button ripple tapLimit=700....></button>
```
### `splashOpacity`
This input property is used to set the opacity of ripple at the end of the ripple splash phase.
```html
  <button ripple splashOpacity=0.7....></button>
```

### `activeClass`
Sometimes you already have a custom active class to animate your element active state using style sheet. Then you can use `activeClass` input to change the default `activate` class.
```html
  // at your style sheet
  .active {
    ...
  }

  // before and after ripple effect
  <button ripple activeClass="active" class>
    ...
  </buttom>

  // during ripple effect class 'active' inserted by directive
  <button ripple activeClass="active" class="active">
    ...
  </buttom>

```
In this scenario, you can combine with ripple no background option at configuration
```ts
...
  const myRippleConfigs: RippleConfigs = {
    ...
    backgroundIncluded: false,
    ...
  }

...
  providers: [
    ...
    {provide: GLOBAL_RIPPLE_CONFIGS, useValue: myRippleConfigs}
  ]
...  

```
<br>