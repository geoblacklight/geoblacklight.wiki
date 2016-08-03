The GeoBlacklight Schema is a metadata schema for GIS resource discovery. This schema focuses on discovery use cases for patrons and analysts in a research library setting, although it is likely useful in other settings. Text search, faceted search and refinement, and spatial search and relevancy are among the primary features that the schema enables. The schema design supports a variety of discovery applications and GIS data types. We especially wanted to provide for contextual collection-oriented discovery applications as well as traditional portal applications.

The [current version](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.md) of the schema is available as a [JSON-Schema file](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.json). This file format provides support for data validation via a [variety of tools](http://json-schema.org).

## Identifiers vs. Slugs

An identifier is a unique identifier for layer as a [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). It should be globally unique across all institutions, assumed not to be end-user visible, and is usually of the form `http://institution/id`. Some examples of identifiers include:

* `http://purl.stanford.edu/vr593vj7147`
* `http://hdl.handle.net/2451/34708`
* `urn:example.org:ad0e6ebc-824e-4450-a0d9-987f2232724f`

A slug identifies a layer in, ideally, human-readable keywords. This value is visible to the user and used for Permalinks. The value should be alpha-numeric characters separated by dashes, and is typically of the form `institution-keyword1-keyword2`. It should also be globally unique across all institutions in *your* GeoBlacklight index. Some examples of slugs include:

* `india-map`
* `stanford-andhra-pradesh-village-boundaries`
* `stanford-aa111bb2222`
* `abc123`

## Resources

* An earlier version of this schema and the motivations behind its design is published in the Code4Lib Journal: "[A Metadata Schema for Geospatial Resource Discovery Use Cases](http://journal.code4lib.org/articles/9710)"
* [GeoCombine](https://github.com/OpenGeoMetadata/GeoCombine) is a toolkit for schema generation and transformations.