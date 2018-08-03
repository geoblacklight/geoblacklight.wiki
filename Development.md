## Getting Started

Clone the repository
```
git clone git@github.com:geoblacklight/geoblacklight.git
```

Create a test app (created at `.internal_test_app`)
 ```
 cd geoblacklight/
 rake engine_cart:generate
```

## Run Tests
```
rake ci
```

#### To run tests separately
```
rake geoblacklight:solr
```
Then, in another terminal window:
```
rspec spec/
```

## Run Test App

```
rake geoblacklight:server
```

#### To run Solr and rails server separately
```
rake geoblacklight:solr
```
Then, in another terminal window:
```
rake engine_cart:server
```

## Browser Testing

Cross-browser testing provided by:

<a href="https://www.browserstack.com/"><img src="https://user-images.githubusercontent.com/784196/43614155-d65e3f98-9677-11e8-8ecf-89f0746f91e0.png" width="150"></a>