[#588](https://github.com/geoblacklight/geoblacklight/pull/588) added index map discovery and preview to GeoBlacklight. Index map preview can be added to a layer by adding an accessible url to a GeoJSON file in a layer's `dct_references_s` section.

```json
"dct_references_s": "{\"https://openindexmaps.org\": \"https://gist.githubusercontent.com/mejackreed/4a44f1f7cc4fbb926068738e903a9e96/raw/fedfb0e599d647920f084627b7dca8f88a358757/stanford-fb897vt9938.geojson\"}",
```

Index maps should be created using the [OpenIndexMaps](https://openindexmaps.github.io) specification.

## Customizing index map display
The index map preview can be customized by overriding the Handlebars template `index_map_info.hbs` and/or overriding the `GeoBlacklight.Util.indexMapTemplate` method.