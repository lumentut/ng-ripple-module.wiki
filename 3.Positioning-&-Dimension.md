### Element Positioning
Both `ripple-core` element and `ripple-bg` element are positioned using the `top`, and `left` properties. So you have to make sure that the host element position method property is `relative` positioned to make the ripple and its background reside correctly in the host.<br>
As an alternative, you can use a reusable class and then use it together with the `ripple` directive.

```html
// your_project_root/src/style.scss
.relative {
   position: relative;
}

// somewhere in your component template ... .html
<button ripple class="relative">
   ...
</button>
```
**Note:**
Please make sure that your host has not got `position: relative` from other style sheet rules before implementing reusable class above.
### Element Dimension
Since the ripple core component and its background component get dimension from the host, then you have to make sure that the host element has a dimension that can be used by the ripple component as a dimension reference.
<br>