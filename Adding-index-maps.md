[#588](https://github.com/geoblacklight/geoblacklight/pull/588) added index map discovery and preview to GeoBlacklight. Index map preview can be added to a layer by adding an accessible url to a GeoJSON file in a layer's `dct_references_s` section.

```json
"dct_references_s": "{\"https://openindexmaps.org\": \"https://gist.githubusercontent.com/mejackreed/4a44f1f7cc4fbb926068738e903a9e96/raw/fedfb0e599d647920f084627b7dca8f88a358757/stanford-fb897vt9938.geojson\"}",
```

Index maps should be created using the [OpenIndexMaps](https://openindexmaps.org) specification.  In GeoBlacklight, the `label` property will be used for the tooltip that appears when the user hovers over a feature on the index map.

For a tutorial on creating OpenIndexMaps JSON for GeoBlacklight, see the [Creating GeoJSON for OpenIndexMaps](https://kgjenkins.github.io/openindexmaps-workshop/) workshop documents.

## Customizing index map display
The index map preview can be customized by overriding the Handlebars template `index_map_info.hbs` and/or overriding the `GeoBlacklight.Util.indexMapTemplate` method.

[#759](https://github.com/geoblacklight/geoblacklight/pull/759) added selection styling for GeoJSON index map features and adjusted where style customizations are set. Styling for index map features can be customized in `settings.yml`. Any style that is set in the `DEFAULT` section will be applied to all feature states unless overwritten within each specific state. Style options follow the [Leaflet Path Options](https://leafletjs.com/reference-1.4.0.html#path), so any new style added should be from those available. 