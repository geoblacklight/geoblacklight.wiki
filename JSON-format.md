GeoBlacklight Metadata is formatted as flat JSON files. These files can be shared with the community in [OpenGeoMetadata](https://github.com/OpenGeoMetadata).

## Terms to know 
### `key:value` pairs
  * In the GeoBlacklight schema, the `key` is either a metadata field name or an external reference URI.
  * The `value` is the string, array, boolean, integer, etc. that goes in the field.  Strings are surrounded by "parentheses."

### Arrays
  * an ordered collection of items
  * surrounded by [square brackets]
  * used for fields that can have multiple values, such as `dc_subject_sm` or multiple download links within the References element.

### Objects 
  * consists of `key:value` pairs inside of {curly brackets}
  * brackets are often put on a separate line just for readability.

### Escaped characters
  * Certain characters are reserved for the JSON format.
  * If these characters are present in a string, they must be preceded by a backslash `\` in order for the JSON to function properly.
  * In the GeoBlacklight schema, the parentheses `"` and the forward slashes `/` in URLs must be escaped with a backslash `\`

### Stringified
  * The `dct_references_s` field in the GeoBlacklight JSON is sometimes referred to as "stringified JSON". It looks like an Object, but is actually a string.
  * This is discernable in the examples below by the presence of the backslash `\` throughout the field. 


## Examples
Here is an example of a complete GeoBlacklight Metadata JSON file with a custom namespaced field called `stanford_rights_metadata_s`.

```json
{
  "dc_identifier_s": "http://purl.stanford.edu/dp018hs9766",
  "dc_title_s": "1-Meter Shaded Relief Multibeam Bathymetry Image (Color): Elkhorn Slough, California, 2005",
  "dc_description_s": "This layer is a 10-color shaded relief GeoTIFF that contains high-resolution bathymetric data collected from the Elkhorn Slough region of Monterey Bay, California. The survey for Elkhorn Slough was conducted 8/12/2005 - 8/15/2005. Elkhorn Slough, one of the largest remaining coastal wetlands in California, has been directly subjected to tidal scour since the opening of Moss Landing Harbor in 1946. This erosion endangers the habitat of several rare and endangered species and disrupts the wetland ecosystem as a whole. In 2003, the Seafloor Mapping Lab of California State University, Monterey Bay created the most detailed bathymetry model of the Slough to date using a combination of multi-beam sonar, single-beam sonar and aerial photography. This layer was created as part of the California Seafloor Mapping Project.This project was conducted to determine changes in the pattern of erosion and deposition in Elkhorn Slough since surveys conducted in 1993, 2001 and 2003. Marine data offered here represent the efforts of a comprehensive state waters mapping program for California launched by the California State Coastal Conservancy, Ocean Protection Council, Department of Fish and Game, and the NOAA National Marine Sanctuary Program. The ultimate goal is the creation of a high-resolution 1:24,000 scale geologic and habitat base map series covering all of California's 14,500 km2 state waters out to the 3 mile limit, and support of the state's Marine Life Protection Act Initiative (MLPA) goal to create a statewide network of Marine Protected Areas (MPAs). This statewide project requires, involves and leverages expertise from industry, resource management agencies and academia. The tiered mapping campaign involves the use of state-of-the-art sonar, LIDAR (aerial laser) and video seafloor mapping technologies; computer aided classification and visualization; expert geologic and habitat interpretations codified into strip maps spanning California's land/sea boundary; and the creation of an online, publicly accessible data repository for the dissemination of all mapping products.\n",
  "dc_rights_s": "Restricted",
  "dct_provenance_s": "Stanford",
  "dct_references_s": "{\"http:\/\/schema.org/url\":\"http:\/\/purl.stanford.edu\/dp018hs9766\",\"http:\/\/schema.org/downloadUrl\":\"http://stacks.stanford.edu/file/druid:dp018hs9766/data.zip\",\"http:\/\/www.loc.gov/mods/v3\":\"http:\/\/purl.stanford.edu/dp018hs9766.mods\",\"http://www.isotc211.org/schemas/2005/gmd/\":\"https://raw.githubusercontent.com/OpenGeoMetadata/edu.stanford.purl/master/dp/018/hs/9766/iso19139.xml\"}",
  "layer_id_s": "druid:dp018hs9766",
  "layer_slug_s": "stanford-dp018hs9766",
  "layer_geom_type_s": "Raster",
  "layer_modified_dt": "2015-04-16T23:09:17Z",
  "dc_format_s": "GeoTIFF",
  "dc_language_s": "English",
  "dc_type_s": "Dataset",
  "dc_publisher_s": "Seafloor Mapping Lab",
  "dc_creator_sm": [
    "Seafloor Mapping Lab"
  ],
  "dc_subject_sm": [
    "Continental margins",
    "Multibeam mapping",
    "Elevation",
    "Imagery and Base Maps",
    "Inland Waters"
  ],
  "dct_issued_s": "2005",
  "dct_temporal_sm": [
    "2005"
  ],
  "dct_spatial_sm": [
    "Elkhorn Slough (Calif.)",
    "Monterey Bay (Calif.)"
  ],
  "solr_geom": "ENVELOPE(-121.7948738, -121.7389503, 36.8606925, 36.8085911)",
  "solr_year_i": 2005,
  "stanford_rights_metadata_s": "<?xml version=\"1.0\"?>\n<rightsMetadata>\n  <access type=\"discover\">\n    <machine>\n      <world/>\n    </machine>\n  </access>\n  <access type=\"read\">\n    <machine>\n      <group>Stanford</group>\n    </machine>\n  </access>\n  <use>\n    <human type=\"useAndReproduction\">These data are licensed by Stanford Libraries and are available to Stanford University affiliates only. Affiliates are limited to current faculty, staff and students. These data may not be reproduced or used for any purpose without permission. For more information please contact brannerlibrary@stanford.edu.</human>\n    <human type=\"creativeCommons\"/>\n    <machine type=\"creativeCommons\"/>\n  </use>\n  <copyright>\n    <human>Copyright ownership resides with the originator.</human>\n  </copyright>\n</rightsMetadata>\n",
  "geoblacklight_version": "1.0"
}
```

This example includes multiple downloads in the `dct_references_s` field.
```
{
  "geoblacklight_version": "1.0",
  "dc_identifier_s": "https://cugir.library.cornell.edu/catalog/cugir-007950",
  "dc_title_s": "Test record with additional download formats",
  "dc_description_s": "This is a test record containing new-style references as nested child documents.  In addition to the origianl shapefile download, the references section contains additional PDF and KMZ downloads.",
  "dc_rights_s": "Public",
  "dct_provenance_s": "Cornell",
  "dct_references_s": "{\"http:\/\/schema.org\/downloadUrl\":[{\"url\":\"https:\/\/cugir-data.s3.amazonaws.com\/00\/79\/50\/cugir-007950.zip\",\"label\":\"Shapefile\"},{\"url\":\"https:\/\/cugir-data.s3.amazonaws.com\/00\/79\/50\/agBROO.pdf\",\"label\":\"PDF\"},{\"url\":\"https:\/\/cugir-data.s3.amazonaws.com\/00\/79\/50\/agBROO2011.kmz\",\"label\":\"KMZ\"}],\"http:\/\/www.opengis.net\/cat\/csw\/csdgm\":\"https:\/\/cugir-data.s3.amazonaws.com\/00\/79\/50\/fgdc.xml\",\"http:\/\/www.w3.org\/1999\/xhtml\":\"https:\/\/cugir-data.s3.amazonaws.com\/00\/79\/50\/fgdc.html\",\"http:\/\/www.opengis.net\/def\/serviceType\/ogc\/wfs\":\"https:\/\/cugir.library.cornell.edu\/geoserver\/cugir\/wfs\",\"http:\/\/www.opengis.net\/def\/serviceType\/ogc\/wms\":\"https:\/\/cugir.library.cornell.edu\/geoserver\/cugir\/wms\"}",
  "layer_id_s": "cugir007950",
  "layer_slug_s": "cugir-007950",
  "dc_type_s": "Dataset",
  "dc_format_s": "Shapefile",
  "layer_geom_type_s": "Polygon",
  "layer_modified_dt": "2019-05-24T00:00:00Z",
  "dc_creator_sm": [
    "Cornell Institute for Resource Information Sciences (Cornell IRIS)",
    "NYS Department of Agriculture and Markets"
  ],
  "dc_subject_sm": [
    "New York State Agricultural District boundaries",
    "Agriculture and Markets",
    "Agricultural Districts Mapping Program"
  ],
  "dct_spatial_sm": ["Broome County NY"],
  "dct_issued_s": "2011-02-28",
  "dct_temporal_sm": ["2011"],
  "dct_isPartOf_sm": ["Agricultural Districts (NYS Ag and Markets)"],
  "solr_geom": "ENVELOPE(-76.12987, -75.42034, 42.414648, 41.997963)",
  "solr_year_i": 2011
}
```