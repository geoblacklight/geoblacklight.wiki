GeoBlacklight supports adding customized Leaflet plugin controls to the maps. This can useful for adding a [geocoding](http://leafletjs.com/plugins#geocoding) or [fullscreen](http://leafletjs.com/plugins#fullscreen-controls). This guide will walkthrough adding the [Leaflet.fullscreen](https://github.com/Leaflet/Leaflet.fullscreen) control plugin.

## Add required Javascript and CSS
To add a custom control, first make sure that you require the needed JavaScript and/or CSS styles in your GeoBlacklight application.

```javascript
// In your applications's app/assets/javascripts/geoblacklight.js

//= require geoblacklight/geoblacklight
//= require geoblacklight/basemaps
//= require geoblacklight/controls
//= require geoblacklight/viewers
//= require geoblacklight/modules
//= require geoblacklight/downloaders
//= require leaflet-iiif
//= require esri-leaflet
//= require readmore.min

//= require Leaflet.fullscreen.js
```

You should do something similar for vendor css files and images. GeoBlacklight uses the [Rails asset pipeline](http://guides.rubyonrails.org/asset_pipeline.html) for asset management. Vendor maintained files should usually be added under `./vendor/assets`.

```scss
// In your applications's app/assets/stylesheets/geoblacklight.css.scss
/*
*= require geoblacklight/application
*= require leaflet.fullscreen
*/
```

## Configure your settings

Next, you need to configure your settings to tell the viewers to load your control. Your application's `settings.yml` should look something like this:

```yml
...
OPACITY_CONTROL: &opacity_control
  CONTROLS:
    - 'Opacity'

LEAFLET:
  MAP:
  LAYERS:
  VIEWERS:
    WMS:
      <<: *opacity_control
    TILEDMAPLAYER:
      <<: *opacity_control
    FEATURELAYER:
      <<: *opacity_control
    DYNAMICMAPLAYER:
      <<: *opacity_control
    IMAGEMAPLAYER:
      <<: *opacity_control
...
```

Let's say you want to add the fullscreen control for just your WMS viewer. You will need to update your `WMS` viewer controls to add it like so:

```yml
...
  VIEWERS:
      WMS:
        CONTROLS:
          - 'Opacity'
          - 'Fullscreen'
...
```

## Initialize your plugin

Finally you need to initialize your controls like this. You can initialize the plugin with additional options.

```javascript
// In your applications's app/assets/javascripts/geoblacklight.js
...
//= require Leaflet.fullscreen.js

GeoBlacklight.Controls.Fullscreen = function() {
  this.map.addControl(new L.Control.Fullscreen({
    position: 'topright'
  }));
};
```

You should now have a working fullscreen button in your application!

![GeoBlacklight WMS viewer with Fullscreen plugin](https://cloud.githubusercontent.com/assets/1656824/14321740/5270d6f4-fbcf-11e5-92f5-dbfe00a7d5a4.png)