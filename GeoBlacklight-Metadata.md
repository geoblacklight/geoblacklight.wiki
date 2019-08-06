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