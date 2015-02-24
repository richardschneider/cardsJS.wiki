The rendering of a fan layout, `<div class='hand fan> ... </div>`, is controlled by the `radius` and the `spacing` parameters.

| Parameter | Description |
| --------- | ----------- |
| `radius` | The radius of the circle under the fan of cards. Controls the overall curvature of the fan. Small values means higher curvature. The default value is 400. |
| `spacing` | The percentage of the card that is shown.  The default value is 0.2 |

## javascript

The parameters for all fan layouts on the page can be changed with the following javascript

```javascript
cards.options.radius = 200;
cards.options.spacing = 0.4;
```

## html

The parameters for a specific fan layout can be changed with the `data-hand` attribute

```html
<div class='hand fan' data-fan='radius: 200; spacing: 0.4;'>
  ...
</div>
```
