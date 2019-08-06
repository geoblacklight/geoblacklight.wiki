The GeoBlacklight Schema is a metadata schema for GIS resource discovery, and focuses solely on discovery use cases. Text search, faceted search and refinement, and spatial search and relevancy are among the primary features that the schema enables.

## Features
* a set of elements used by the GeoBlacklight application
* based on Dublin Core, with custom elements added for spatial values
* designed to help users find items
* not designed for complete technical documentation, such as a GIS processing history.
* includes elements for external links, such as downloads, web services, or supplemental metadata
* records are formatted as JSON files

## Layers
The entire schema is organized around "layers" as the unit of description. Each layer corresponds to a single set of data that can be described, downloaded, and previewed (typically). For example, these data of [census boundaries](https://earthworks.stanford.edu/catalog/stanford-rf385pb1942) is considered a single layer in GeoBlacklight.


> A layer is a specific unit of data that contains a set of geospatial features, a metadata description, and a feature catalog. For example, a census layer would have the geometries of census tracts and the demographic results within each tract. -- from [Hardy & Durante (2014)](http://journal.code4lib.org/articles/9710)

## Fields
See the [current version](GeoBlacklight-1.0-Metadata-Elements) of the schema for field descriptions and values.

### Required

These metadata are required for the core GeoBlacklight features.

* Identifier(`dc_identifier_s`)
* Slug(`layer_slug_s`)
* Title (`dc_title_s`)
* Bounding box (`solr_geom`)
* Holding Institution (`dct_provenance_s`)
* Rights (`dc_rights_s`)
* Schema Version (`geoblacklight_version`)

#### Example

```json
{
  "geoblacklight_version": "1.0",
  "dc_identifier_s": "http://purl.stanford.edu/rf385pb1942",
  "layer_slug_s": "stanford-rf385pb1942",
  "dc_title_s": "Census Places, 1990 - San Francisco Bay Area, California",
  "dc_rights_s": "Public",
  "dct_provenance_s": "Stanford",
  "solr_geom": "ENVELOPE(-123.174941, -121.520451, 38.818479, 36.975699)"
}
```

### Recommended, but Optional

These metadata are recommended to enable extra GeoBlacklight features, like preview and download, and to improve the user experience.

* Description (`dc_description_s`)
* Geometry type (`layer_geom_type_s`)
* [External References](External-references) (`dct_references_s`)
* Layer Identifier for external services (`layer_id_s`)

### Optional

These metadata are primarly used for faceting and to improve the user experience.

* Author(s) (`dc_creator_sm`)
* Collection (`dct_isPartOf_sm`)
* Date(s) for layer data (`dct_temporal_sm`)
* File format (`dc_format_s`)
* Issued date (`dct_issued_dt`)
* Language (`dc_language_s`)
* Originating Layer data (`dc_source_sm`)
* Placename(s) (`dct_spatial_sm`)
* Publisher (`dc_publisher_s`)
* Subject(s) (`dc_subject_sm`)
* Type (`dc_type_s`)

### Custom Fields

If an organization wishes to implement a custom metadata field for their GeoBlacklight instance, the naming schema should reference the organization and be developed as follows:

"organization_element_name_solrfieldtype"

Examples:
* `stanford_rights_metadata_s`
* `b1g_centroid_ss`
* `nyu_addl_downloads_s`

