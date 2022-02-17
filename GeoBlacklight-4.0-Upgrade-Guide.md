**Please note: GeoBlacklight v4.0.0 is currently a pre-production, alpha release.** A final v4.0.0 release will be released in the future.

## Aardvark Metadata Schema by Default
This release is the first to feature GeoBlacklight's new Aardvark metadata schema by default. Find additional information and details about Aardvark at [OpenGeoMetadata](https://opengeometadata.github.io/docs/aboutAardvark/).

### Upgrade Notes

#### Gemfile
Upgrade your GeoBlacklight dependency to `4.0.0.pre.alpha.3`

#### Data Migration

Migrate your Solr documents from the GBLv1 metadata standard to Aardvark. Contact the GeoBlacklight community for assistance and access to migration tools still under development.

#### Apache Solr 
GeoBlacklight's Solr configuration files are updated to support the Aardvark's metadata element list. See the default versions of schema.xml and solrconfig.xml and update your local files as necessary.

#### Application Configuration
Review the configuration files for your GBL instance. You will need to update your `settings.yml` file and `catalog_controller.rb` file to use the new Aardvark field mappings. See the default versions of these files in GeoBlacklight v4 and alter your files as necessary:

* [settings.yml](https://github.com/geoblacklight/geoblacklight/blob/main/lib/generators/geoblacklight/templates/settings.yml) / Details below
* [catalog_controller.rb](https://github.com/geoblacklight/geoblacklight/blob/main/lib/generators/geoblacklight/templates/catalog_controller.rb) / Details below

You will also need to search your local application code for any old `Settings.FIELDS.X` mappings and update them as necessary.

#### settings.yml
List of GBL v4 settings.yml changes:

* Solr field mappings: Settings.FIELDS
* Relationships to display: Settings.RELATIONSHIPS_SHOWN
* Parent/Child SVG Icon titles (https://github.com/geoblacklight/geoblacklight/pull/1166/files)

GeoBlacklight's "Map" view is still the default search result view in GBL v4, but a GBL v3 catalog_controller.rb needs

#### Homepage
The `_homepage_text.html.erb` view partial has been updated to use a view component for rendering the featured facets feature. You should update any local customizations to this file to use the components.