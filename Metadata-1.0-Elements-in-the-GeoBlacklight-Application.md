This page describes how GeoBlacklight uses the metadata fields for the legacy schema, Metadata 1.0

The metadata drives many functions and display in the GeoBlacklight application. The following table indicates which elements will cause errors if missing in the metadata and how each interacts with a default installation of GeoBlacklight:

|Element name         |Application errors if missing value                                                 |Application interaction                                                           |
|---------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
|dc_identifier_s      |                                                                                    |                                                                               |
|dc_rights_s          |record will not display                                                             |displays padlock icon, controls layer access, and `Access` facet                                |
|dc_title_s           |if missing, slug will display as title                                              |Title field on show page                                                       |
|dct_provenance_s     |required for page to display in GeoBlacklight version 2.2.1 and below.            |displays institutional icon, `Institution` facet, and "Held by" field on show page|
|geoblacklight_version|                                                                                    |                                                                               |
|layer_slug_s         |will not load to Solr (assuming it is configured as key)                            |solr key and item slug                                                         |
|solr_geom            |                                                                                    |enables spatial search and displays as a bounding box                         |
|solr_year_i          |                                                                                    |`Year` facet and field on show page and the optional Blacklight Range Limit gem  |
|dc_creator_sm        |                                                                                    |`Author` facet and field on show page                                            |
|dc_description_s     |                                                                                    |Description field on show page                                                 |
|dc_format_s          |Required if download link is included and if it is configured as a single key:value pair. [See the Multiple Downloads guide for more information.](https://github.com/geoblacklight/geoblacklight/wiki/Multiple-Download-Links) |label for item in the download button and displays in `Format` facet                                          |
|dc_language_sm       |                                                                                    |                                                                               |
|dc_publisher_sm      |                                                                                    |`Publisher` facet and field on show page                                         |
|dc_source_sm         |                                                                                    |enables data relations widget                                                  |
|dc_subject_sm        |                                                                                    |`Subject` facet and field on show page                                           |
|dc_type_s            |                                                                                    |                                                                               |
|dct_isPartOf_sm      |                                                                                    |`Collection` facet                                                               |
|dct_issued_s         |                                                                                    |                                                                               |
|dct_references_s     |                                                                                    |Used for all external links and associated display                             |
|dct_spatial_sm       |                                                                                    |`Place` facet and field on show page                                             |
|dct_temporal_sm      |                                                                                    |                                                                               |
|layer_geom_type_s    |missing values may cause javascript errors in GeoBlacklight version 2.2.1 and below.|displays geometry type icon and `Geometry Type` facet                                                    |
|layer_id_s           |                                                                                    |Displays layer in map preview                                                  |
|layer_modified_dt    |                                                                                    |                                                                               |
|suppressed_b         |                                                                                    |Suppresses item from search results                                            |
