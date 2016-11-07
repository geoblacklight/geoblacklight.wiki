Beginning with v1.3.0, GeoBlacklight supports simple visualization of parent/children relations between records in a catalog. When records that were derived from a parent record point back to that parent, it enables a toolbar widget that displays the relation.

To make use of this, we have introduced support for a "source" field in GeoBlacklight metadata records. The actual key of this field is arbitrary –– just make sure that `Settings.FIELDS.SOURCE` properly reflects what you want to use –– but the GeoBlacklight schema requires the use of the Dublin Core field `dc_source_sm`.

The responsibility of this field is to point to a parent document (or a document from which the current one is derived). The value should be the `layer_slug_s` of that parent (or parents), which also resides in your catalog. No modifications need to be made to the parent record to point back towards the derived records.

Here is an example use of the `dc_source_sm` field:
```json
  "dc_source_sm": [
    "nyu_2451_34635",
    "nyu_2451_34636"
  ],
```
In the above case, the record being described is derived from two different records in the catalog (namely, `nyu_2451_34635` and `nyu_2451_34636`).

Now, when navigating to the show page for either the current record, or one of the two parent records, a user will see something like this:


This functionality also provides a HTML and JSON API for viewing all parent/child datasets for a record. The route used is:
`localhost:3000/catalog/fake-record-001/relations`

A sample JSON response for a record with two parents and no children might look like this:
```json
{
  "ancestors": {
    "numFound": 2,
    "start": 0,
    "docs": [
      {
        "dc_title_s": "2016 NYC Geodatabase, ArcGIS Version (jan2016)",
        "layer_slug_s": "nyu_2451_34636"
      },
      {
        "dc_title_s": "2016 NYC Geodatabase, Open Source Version (jan2016)",
        "layer_slug_s": "nyu_2451_34635"
      }
    ]
  },
  "descendants": {
    "numFound": 0,
    "start": 0,
    "docs": []
  },
  "current_doc": "nyu_2451_34513"
}
```
