Every [events](https://github.com/yohaneslumentut/ng-ripple-module/wiki/Ripple-Events) provides by this module  will return a custom event object. The returned value is an `RippleEvent` object as shown below:
```ts
target: HTMLElement;      // your host element
type: string;             // rtap | rpress | rpressup | rclick
timestamp: number;        // timestamp when the event emitted
clientX: number;          // center coordinate X of your host element
clientY: number;          // center coordinate Y of your host element
clientRect: ClientRect;   // host element ClientRect detail data
navLink: string           // host element navigation link
```