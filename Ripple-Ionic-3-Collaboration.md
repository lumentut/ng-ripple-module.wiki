## Ionic 3 Collaboration
Ionic lets web developers build, test, and deploy cross-platform hybrid mobile apps easier than ever. Below are examples of ripple directive in Ionic 3 application. Don't forget to set the host element style position property into `relative` on your custom class.

```ts

...

@Component({
  selector: 'page-home',
  styles: [
    `:host .circle {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      position: relative;
    }`,
    `:host .rectangle.card {
      width: 100%;
      height: 156px;
      border-radius: 5px;
      position: relative;
      margin: 0;
    }`,
    `:host ul {
      padding: 0;
    }`,
    `:host li {
      height: 70px;
      line-height: 70px;
    }`
  ],
  template: `
    <ion-header>
      ...
    </ion-header>
    <ion-content padding>

    ...

    <h2>Centered Ripple</h2>
    <p>
      <button ripple light centered-ripple
        class="circle button-md-primary"
        (rtap)="onTap($event)"
        (rpress)="onPress($event)"
        (rpressup)="onPressup($event)">
      </button>
    </p>
    <br>

    <h2>Draggable ripple</h2>
    <p>
      <button ripple light 
        class="circle button-md-primary"
        (rtap)="onTap($event)"
        (rpress)="onPress($event)"
        (rpressup)="onPressup($event)">
      </button>
    </p>
    <br>
    <p>
      <button ripple
        fillTransition="1000ms linear"
        rippleBgColor="rgba(0,0,0,0.05)"
        activeBgColor="rgba(0,0,0,0.035)"
        class="rectangle card card-md"
        (rtap)="onTap($event)"
        (rpress)="onPress($event)"
        (rpressup)="onPressup($event)">
      </button>
    </p>
    <br>

    <h2>Fixed/Scrollable ripple</h2>
    <p>
      <button ripple light  fixed-ripple
        class="circle button-md-primary"
        (rtap)="onTap($event)"
        (rpress)="onPress($event)"
        (rpressup)="onPressup($event)">
      </button>
    </p>
    <br>
    <p>
      <button ripple fixed-ripple
        fillTransition="1000ms linear"
        rippleBgColor="rgba(0,0,0,0.05)"
        activeBgColor="rgba(0,0,0,0.035)"
        class="rectangle card card-md"
        (rtap)="onTap($event)"
        (rpress)="onPress($event)"
        (rpressup)="onPressup($event)">
      </button>
    </p>

    <br>
    <h2>List Item</h2>
    <ul>
      <li *ngFor="let item of [1,2,3,4,5,6,7]" (rtap)="itemTap($event)"
        class="item item-block item-md"
        ripple fixed-ripple
        rippleBgColor="rgba(0,0,0,0.05)"
        activeBgColor="rgba(0,0,0,0.035)"
        fillTransition="1500ms linear"
        splashTransition="180ms cubic-bezier(0.2,0.05,0.2,1)"
        >
        List Item {{item}}
      </li>
    </ul>

    <br>
    <h2>Fixed/ Un-scrollable Button</h2>
    <button ripple light class="disable-hover button button-md button-default 
      button-default-md button-large button-large-md button-md-primary">
      Default
    </button>

    <br>
    <button ripple light class="disable-hover button button-md button-default 
      button-default-md button-large button-large-md button-md-dark">
      Default
    </button>

    <br>
    <button ripple class="disable-hover button button-md button-default 
      button-default-md button-large button-large-md button-md-light">
      Default
    </button>

    <br>
    <button ripple class="disable-hover button button-md button-default 
      button-default-md button-block button-block-md button-md-light">
      Default
    </button>

    <br>
    <button ripple light 
      class="disable-hover button button-md button-large button-large-md 
      button-round button-round-md button-md-secondary">
      <span class="button-inner">
        <ion-icon name="home" role="img" 
              class="icon icon-md ion-md-home" 
                aria-label="home">
            </ion-icon>
            Home
      </span>
    </button>
    <br>
    
    <br>
    <h2>Ionic button</h2>
    <p>It is better not to use ion-button directive directly. <br>
       It is highly recomended to use its css class instead. These are for example only. <br>
       :)
    </p>
    <p>
      <button ion-button color="light" block ripple>Light</button>
    </p>

    <p>
      <button ion-button block ripple light>Default</button>
    </p>

    <p>
      <button ion-button color="secondary" block ripple light>Secondary</button>
    </p>

    <p>
      <button ion-button color="danger" block ripple light>Danger</button>
    </p>

    <p>
      <button ion-button color="dark" block ripple light>Dark</button>
    </p>

    <p>
      <button ion-button color="light" clear ripple>Light</button>
    </p>

    <p>
      <button ion-button clear ripple>Default</button>
    </p>

    <p>
      <button ion-button color="secondary" clear ripple>Secondary</button>
    </p>

    <p>
      <button ion-button color="danger" clear ripple>Danger</button>
    </p>

    <p>
      <button ion-button color="dark" clear ripple>Dark</button>
    </p>

    <p>
      <button ion-button color="light" outline ripple>Light</button>
    </p>

    <p>
      <button ion-button outline ripple>Default</button>
    </p>

    <p>
      <button ion-button color="secondary" outline ripple>Secondary</button>
    </p>

    <p>
      <button ion-button color="danger" outline ripple>Danger</button>
    </p>

    <p>
      <button ion-button color="dark" outline ripple>Dark</button>
    </p>

    <p>
      <button ion-button color="light" small ripple>Light Small</button>
    </p>
    <p>
      <button ion-button small ripple light>Default Small</button>
    </p>
    <p>
      <button ion-button color="secondary" ripple light>Secondary Medium</button>
    </p>

    <p>
      <button ion-button color="danger" medium ripple light>Danger Medium</button>
    </p>
    <p>
      <button ion-button color="dark" large ripple light>Dark Large</button>
    </p>

    ...

    </ion-content>

  `
})
export class HomePage {

  ...

  onTap(event: any){
    console.log(event.type)
  }

  onPress(event: any){
    console.log(event.type)
  }

  onPressup(event: any){
    console.log(event.type)
  }
  
  itemTap(event: any){
    console.log(event)
  }

  ...

}
```

Examples of  ripple at button tag without ionic button directive (utilization of ionic md styling class).<br>
Or you can create your own reusable directive to write the `md classes` into your element for you. 

```html
<button ripple light 
   class="disable-hover button button-md button-default 
   button-default-md button-large button-large-md button-md-primary">
   Default
</button>
```

```html
<button ripple 
  class="disable-hover button button-md button-default
  button-default-md button-block button-block-md button-md-light">
  Default
</button>
```

```html
<button ripple light 
  class="disable-hover button button-md button-large button-large-md
  button-round button-round-md button-md-secondary">
  <span class="button-inner">
    <ion-icon name="home" role="img" 
          class="icon icon-md ion-md-home" 
            aria-label="home">
        </ion-icon>
        Home
  </span>
</button>
```

```html
<button color="light" ripple icon-start
  class="disable-hover button button-md button-default
  button-default-md button-md-light">
  <span class="button-inner">
    <ion-icon name="arrow-back" role="img" 
          class="icon icon-md ion-md-arrow-back" aria-label="arrow back">
        </ion-icon>
        Back
  </span><div class="button-effect"></div>
</button>
```
**Precautio**n: Ionic 3 have its own ripple effect. It is recommended not to use `ripple` directive together with its built in directive like `ion-btn`. Above `ion-btn` example only for example purposes. Please use its stylesheet class instead.