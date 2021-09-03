## Getting Started with Development

This guide is meant to be an overview of running a local instance of GeoBlacklight, making small changes to it, and seeing how those changes look. It assumes that you already have the dependencies installed. For a more in-depth guide to development, see the [series of tutorials on the GeoBlacklight project website.](https://geoblacklight.org/tutorials.html) 
--------
Software you should have installed on your development computer
* Ruby > 2.6.6
* Rails > 6.0
* Git
* Java > 1.8 (Download JDK for local Solr server)
* Node.js > 14.15 LTS
* Yarn > 1.13
---------

To set up a working space, navigate to where you'd like to put your test GeoBlacklight app and then clone the repository
```
git clone git@github.com:geoblacklight/geoblacklight.git
```
Once the files are downloaded, run
```
bundle exec rake geoblacklight:server
```
This command executes everything needed to run a local version of GeoBlacklight. In order to see the version you have running, open a web browser and go to [http://localhost:3000/](http://localhost:3000/). You should be able to navigate around the site. Remember that your Rails server is running locally, so to stop it, run ^C (ctrl + c).

Refer to the Customization pages of the wiki for instructions on making look and feel changes. Refer to the Metadata section of the wiki for instructions on testing new records.

#### To run Solr and Rails server separately

You may decide to run either the Solr server or Rails server separately. With Solr, for instance, run
```
rake geoblacklight:solr
```
Then, open another Terminal window, navigate to the place where your app is located, and run:
```
rake engine_cart:server
```
Once the server is running, you can open a web browser and visit the URL it prompts, usually [http://localhost:8983/solr/#/blacklight-core](http://localhost:8983/solr/#/blacklight-core) to see the admin interface of your test instance of Solr. As before, remember that ^C (ctrl + c) stops the server.

## Running Tests

As you develop and make changes, you may want to run tests on parts of the app to see if any warning occur. You can run the following to test the app
```
rake ci
```
Note that a test like this could take up to 5-6 minutes to complete, or longer. Warnings, deprecations, and other messages will be printed on your Terminal screen.

#### To run tests separately
```
rake geoblacklight:solr
```
Then, in another terminal window:
```
rspec spec/
```
*Note:* It is not necessary to run tests after every change you make. You can, for instance, change the name of a facet field, save your file, and then refresh your browser to see the change. However, if you add a new fixture metadata record, you will have to stop the servers and then restart them so the new file will be indexed.

## Browser Testing

Cross-browser testing provided by:

<a href="https://www.browserstack.com/"><img src="https://user-images.githubusercontent.com/784196/43614155-d65e3f98-9677-11e8-8ecf-89f0746f91e0.png" width="150"></a>