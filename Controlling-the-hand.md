The rendering of a standard hand layout, `<div class='hand> ... </div>`, is controlled by the `flow`, `spacing` and the `width` parameters.

| Parameter | Description |
| --------- | ----------- |
| `radius` | The radius of the circle under the fan of cards. Controls the overall curvature of the fan. Small values means higher curvature. The default value is 400. |
| `spacing` | The percentage of the card that is shown.  The default value is 0.2 |
| `width` | The pixel width of the card image. The height is automatically calculated to maintain the aspect ratio. |

## javascript

The parameters for all fan layouts on the page can be changed with the following javascript

```javascript
cards.options.radius = 200;
cards.options.spacing = 0.4;
cards.options.width = 90;
```

## html

The parameters for a specific fan layout can be changed with the `data-hand` attribute

```html
<div class='hand fan' data-fan='radius: 200; spacing: 0.4; width: 90;'>
  ...
</div>
```

## knockout

The parameters for a specific fan layout are declared with the `fan` binding of the `data-bind` attribute. Parameter values can constant or a `ko.observable`.

```html
<div class='hand' data-bind='fan: {radius: 200, spacing: 0.4, width: 90}'>
  ...
</div>
```
