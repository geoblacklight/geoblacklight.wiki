# How to configure multiple download links (GeoBlacklight Version 3)

Beginning with GeoBlacklight version 3, multiple download links and file formats can be included in a metadata record. 

## How links are configured in GeoBlacklight metadata

* [External references](https://github.com/geoblacklight/geoblacklight/wiki/External-references) (aka external links) in the GeoBlacklight schema are created with `key:value` pairs in the References field (`dct_references_s`).
* Each key corresponds to a URI that defines the type of link, and each value is the URL itself.
* Prior versions of GeoBlacklight only allowed one link value per type of URI.
* In version 3, the value for the download URI (`http://schema.org/downloadUrl`) can be configured as an array. This array can contain one or more links.

## To enable multiple downloads:

1. Make the value for the download URI (`http://schema.org/downloadUrl`) into an array. This means it is enclosed in [square brackets]. 
2. Create one or more objects inside the array. These are enclosed in {curly brackets}.
3. Inside the object, define two `key:value` pairs separated by a comma. 
4. Enclose each key and each value in double quotes:
  * key 1 - `"url":"https://example.com"`
  * key 2 - `"label":"Shapefile"`

[Read more about JSON terminology and the GeoBlacklight JSON structure here.](https://github.com/geoblacklight/geoblacklight/wiki/JSON-format)

## Specifying file formats
* When using an array for downloads, the value after the `label` key will be the text in the **Download** panel button.
* When NOT using an array, the Format field (`dc_format_s`) will be the text in the **Download** panel button. 
* Note that `dc_format_s` is still a single-valued field, and it is configured by default to populate the Format facet.

## Examples of downloads within the References field (all of these methods will work in GeoBlacklight version 3)
### Single download
```
"{"http://schema.org/downloadUrl":"https://cugir-data.s3.amazonaws.com/00/79/50/cugir-007950.zip"}"
```

### Single download as an array
```
"{"http://schema.org/downloadUrl": [
  {
    "url": "https://cugir-data.s3.amazonaws.com/00/79/50/cugir-007950.zip",
    "label": "Shapefile"
  }
]
}"
```

### Multiple downloads
```
"{"http://schema.org/downloadUrl": [
  {
    "url": "https://cugir-data.s3.amazonaws.com/00/79/50/cugir-007950.zip",
    "label": "Shapefile"
  },
  {
    "url": "https://cugir-data.s3.amazonaws.com/00/79/50/agBROO.pdf",
    "label": "PDF"
  },
  {
    "url": "https://cugir-data.s3.amazonaws.com/00/79/50/agBROO2011.kmz",
    "label": "KMZ"
  }
]
}"
```

## Related work
* https://github.com/geoblacklight/geoblacklight/pull/916
* [Example of complete JSON with multiple downloads](https://github.com/geoblacklight/geoblacklight/blob/master/spec/fixtures/solr_documents/multiple-downloads.json)