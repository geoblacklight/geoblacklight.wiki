### Adding SVGs

Adding new SVGs to GeoBlacklight or your local GBL application:

1. Add your new or replacement SVG icon into the app/assets/images/blacklight directory
1. Ensure your SVG icon has an aria-labelledby attribute with a value matching its own filename
1. Write the :en I18n translation entry for the SVG aria label via:

```yaml
    ...
    aria-labels:
      arrow-circle-down: Arrow within a circle, pointing down (icon)
      baruch-cuny: Baruch College (logo)
      new-icon-filename: New icon descriptive text
``` 

Render your new SVG icon using the geoblacklight_icon helper like so:

```erb
<%= geoblacklight_icon('icon-filename') %>
```


### Accessibility

Each SVG in GeoBlacklight has an aria-labelledby value, example:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 32" aria-labelledby="aria-label-berkeley">
  <title>
    berkeley
  </title>
...
```

Aria labels are rendered within Geoblacklight via the render_aria_labels helper. Here's an example of the markup it produces.

<img width="1000" alt="Screen Shot 2019-08-08 at 2 28 58 PM" src="https://user-images.githubusercontent.com/69827/62731970-e65e4600-b9e8-11e9-85de-2f9882611653.png">

### SVG Icon Maintenance

The stock GeoBlacklight SVG icons come from institutional partners and Font Awesome. The [IcoMoon App](https://icomoon.io/app/#/select) was used to generate a working project board of icons.

To view the IcoMoon project board:

1. Visit https://icomoon.io/app/#/select
1. Drag and drop the geoblacklight-icons.json file onto the page

Now you'll see all icons in the project. You can add additional icons, change the default color value, or export to other formats here, ex. PNGs.

<img width="1032" alt="Screen Shot 2019-08-09 at 11 02 51 AM" src="https://user-images.githubusercontent.com/69827/62792672-6641ea00-ba95-11e9-9b02-155d962527b3.png">


