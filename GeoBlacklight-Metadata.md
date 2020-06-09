The GeoBlacklight Schema is a metadata schema for GIS resource discovery, and focuses solely on discovery use cases. Text search, faceted search and refinement, and spatial search and relevancy are among the primary features that the schema enables.

## Features
* based on [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), with custom elements added for spatial values
* designed for discovery - to help users _find_ items
* not designed for complete technical documentation, such as a GIS dataset's processing history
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

See the [Custom Metadata Fields in Use](Custom-Metadata-Fields-in-Use) page for a list of the custom fields currently in use.

### Deprecated Fields
Fields are occasionally deprecated during revisions of the GeoBlacklight Metadata Schema. These deprecated fields may occur in older metadata records.

* `uuid`
* `dc_relation_sm`
* `georss_box_s`
* `georss_point_s`
* `georss_polygon_s`

## Identifiers vs. Slugs vs. Layer_ID

An **identifier** is a unique identifier for layer as a [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). It should be globally unique across all institutions, assumed not to be end-user visible, and is usually of the form `http://institution/id`. Some examples of identifiers include:

* `http://purl.stanford.edu/vr593vj7147`
* `http://hdl.handle.net/2451/34708`
* `urn:example.org:ad0e6ebc-824e-4450-a0d9-987f2232724f`

A **slug** identifies a layer in, ideally, human-readable keywords. This value is visible to the user and used for Permalinks. The value should be alpha-numeric characters separated by dashes, and is typically of the form `institution-keyword1-keyword2`. It should also be globally unique across all institutions in *your* GeoBlacklight index. Some examples of slugs include:

* `india-map`
* `stanford-andhra-pradesh-village-boundaries`
* `stanford-aa111bb2222` (valid, but not ideal as it's not human-readable)

A **layer ID** (`layer_id_s`) identifies a layer in the WxS web services. This value is only used _when_ you have WxS services listed in your external references (`dct_references_s`). Some examples of values include:

* `sde:SDE_DATA.CI_F7PROVINCES_1995`
* `UCB:elev_100ft_polygon`
* `aa111bb2222 `

## External Services

The field `dct_references_s` defines external services and references using the [CatInterOp](https://github.com/OSGeo/Cat-Interop) approach. The field value is a serialized JSON array of key/value pairs, with keys representing XML namespace URI's and values the URL, for example:

```xml
<field name="dct_references_s">
  {
    "http://schema.org/url":"http://purl.stanford.edu/bb509gh7292",
    "http://schema.org/downloadUrl":"http://stacks.stanford.edu/file/druid:bb509gh7292/data.zip",
    "http://www.loc.gov/mods/v3":"http://purl.stanford.edu/bb509gh7292.mods",
    "http://www.isotc211.org/schemas/2005/gmd/":"http://opengeometadata.stanford.edu/metadata/edu.stanford.purl/druid:bb509gh7292/iso19139.xml",
    "http://www.w3.org/1999/xhtml":"http://opengeometadata.stanford.edu/metadata/edu.stanford.purl/druid:bb509gh7292/default.html",
    "http://www.opengis.net/def/serviceType/ogc/wfs":"https://geowebservices-restricted.stanford.edu/geoserver/wfs",
    "http://www.opengis.net/def/serviceType/ogc/wms":"https://geowebservices-restricted.stanford.edu/geoserver/wms"
  }
</field>
```

## Validating Metadata

The current version of the schema is available as a [JSON-Schema file](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.json). This file format provides support for data validation via a [variety of tools](http://json-schema.org). [GeoCombine](https://github.com/OpenGeoMetadata/GeoCombine) also has a [`.valid?` method](http://www.rubydoc.info/gems/geo_combine/0.1.0/GeoCombine/Geoblacklight#valid%3F-instance_method) that makes using these tools simple.

## Viewing Metadata

The metadata that appears on an item's show page is set by a file called 'catalog_controller.rb'. This file is located in the application at “app/controllers/catalog_controller.rb”. [This section of the GeoBlacklight Tutorial](https://geoblacklight.org/tutorial/2015/02/09/customize-your-application.html#customize-metadata-shown) provides more information on customizing the show page.

Other metadata views can be found by appending terms to the end of an item's show page URL. Note that there are some differences in these features between GeoBlacklight 2.0 and earlier versions. See this [this section of the upgrade guide to GeoBlacklight version 2.0](https://github.com/geoblacklight/geoblacklight/wiki/GeoBlacklight-2.0-Upgrade-Guide#update-catalogcontroller) to enable all of these features. The following methods involve adding an extension to the show page URL:

### .xml
produces a Dublin Core XML document in the [OAI_DC schema](https://www.openarchives.org/OAI/2.0/oai_dc.xsd). The fields for this document can be adjusted in the 'solr_document.rb', which is found here: "app/models/solr_document.rb". Example: https://geo.btaa.org/catalog/145055E1-87EF-4D13-B138-4DC3907F3677.xml

### .json
* GeoBlacklight until version 1.9: produces a full metadata file for the item as a flat JSON document 
* GeoBlacklight 2.0+: produces a nested JSON document of the metadata that appears on the item page. This document can be harvested by the [JSON:API](https://jsonapi.org/) protocol.

### /raw
* GeoBlacklight until version 1.9: not available 
* GeoBlacklight 2.0+: displays the full metadata file for the item as a flat JSON document.


