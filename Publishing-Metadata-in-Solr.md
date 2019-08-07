The final step of the metadata workflow is to add the GeoBlacklight JSONs to Solr. Solr is the backend application for GeoBlacklight where all of the metadata is stored and indexed.

## Unique Keys
Solr uses a ‘Unique Key Field’ as the identifier for each document. The GeoBlacklight Metadata Schema was designed with ‘layer_slug_s’ as the Unique Key Field. This is why choosing a methodology that creates unique slugs for each item is necessary.
## Suffixes
The appended suffix for each metadata element is used by Solr to determine what kind of field it is. The following suffixes are part of the GeoBlacklight Metadata Schema or may be used by custom fields.

| Field Suffix  |Type |Description   |Example   |
|---|---|---|---|
| _s  |string   |single string of text   |dc_title_s   |
| _sm  |string array   |multiple strings of text   | dc_subject_sm  |
| _i  |integer   |digits   |solr_year_i   |
| _dt  |date   |Date and time in a specified schema: yyyy-mm-ddT00:00:00   |layer_modified_dt   |
|_b   |boolean   |Values can be "True" or "False"   |suppressed_b   |

Altering suffixes can result in metadata schema incompatibilities across institutions. Many of the GeoBlacklight Metadata Schema elements are single strings. However, some institutions have opted to alter the schema and change certain elements to multiple values. Examples include Publisher and Language. Solr stores these as separate fields. The ramification is that if GeoBlacklight is set up to display a facet for `dc_publisher_s`, it will not pick up values stored in `dc_publisher_sm` in the filter. Therefore, if you are gathering metadata from other institutions, inspect their metadata fields to determine if there will be inconsistencies in your Solr index.

## Adding Metadata Records to Solr
The Solr application identifies each metadata record as a “document.” The process of adding documents to Solr is called “indexing.” If you have access to your Solr Dashboard panel, records could be added manually by pasting them into the Documents pane. However, a process for batch adding, updating, and deleting the records is more practical. Most of the available processes are in the form of command line scripts. See the Tools and Resources page for examples.
