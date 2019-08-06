The first step is to author or collect original metadata for each layer. Depending upon the type of resource and a repository’s chosen workflows, the format of the original metadata may be in different standards or schemas.

### Scenario 1: Geospatial resources without metadata or with very minimal metadata
#### Option A: Create geospatial standards metadata
Many repositories begin the workflow by creating metadata for their resources with a geospatial metadata standard. In the United States, this standard is likely either the [Federal Geographic Data Committee’s Content Standard for Digital Geospatial Metadata (FGDC)](https://www.fgdc.gov/metadata/csdgm-standard) or the [International Organization for Standardization 191xx series (ISO)](https://www.fgdc.gov/metadata/iso-standards).

The most commonly used tool for creating geospatial standards metadata is Esri’s ArcCatalog or ArcGIS Pro (versions 2.2 and above). These applications create metadata in a proprietary format, called the ArcGIS 1.0 Metadata format, and use built-in XSLs to transform and export this format to FGDC or ISO as XML files.

ArcCatalog and ArcGIS Pro are limited in their default capabilities for batch metadata processing. Visit the Metadata Tools and Resources page to view custom scripts and tools for additional metadata authoring techniques.

#### Option B: Create GeoBlacklight metadata directly
Other repositories skip Option A and use a spreadsheet or Dublin Core based metadata editor to create only the values needed for the GeoBlacklight metadata schema. Although users benefit from the more complete information that can be added to an FGDC or ISO document, these standards are not needed to run GeoBlacklight.


***

### Scenario 2: Obtain existing metadata files
In many cases, repositories will be adding resources that already have metadata. 
#### Geospatial data 
Researchers and data providers ideally create standards metadata for their datasets, and repositories may only need to validate or augment the metadata.

A large amount of publicly available geospatial data does not have ISO or FGDC. However, it often features some kind of discovery metadata schema that is sufficient for creating GeoBlacklight schema records. For example, resources from public data portals, such as Socrata or ArcGIS Hub, will have metadata available in the [DCAT schema](https://www.w3.org/TR/vocab-dcat/). The metadata catalog for these portals can be accessed by appending “/data.json” to the end of the portal’s base URL. Other data portals may use a custom metadata schema, but most have APIs that can be programmatically parsed to obtain metadata for each record.
 
#### Scanned Maps
Scanned maps from library catalogs should have MARC catalog records, and they should be able to supply the repository with metadata in the .MRC or MARC XML file format. 


***

Once the metadata is complete, it needs to be transformed into GeoBlacklight Schema JSONs. [See Transforming metadata.](Transforming-metadata)