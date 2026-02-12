# rust-poc-unit-and-integration-test-sample
Real world code examples implemented with unit test cases and integration test cases.

How to samples of Rust testing libraries:
* mockall
* rstest
* serial-test
* wiremock

## Assumptions
### Required configuration
* you have the basic concepts about Rust language. 
* you have the basic concepts about unit test cases (act, arrange, assert). 
* you have the basic concepts about unit integration cases. 

## End-points
### Health
#### health check end-point
Request sample:
```
curl --request GET --url https://localhost:8097/health
```
Response sample:
```
{"status":"server is running"}
``` 

### Foo
#### foo get end-point
Request sample:
```
curl --request GET \
  --url 'localhost:8097/api/v1/foo/all?third_party_url=http%3A%2F%2Fwww.google.com' \
  --header 'Content-Type: application/json'
```
Response sample:
```
raw response with 3rd Party API response as String
``` 

#### foo post end-point
Request sample:
```
curl --request POST \
  --url http://localhost:8097/api/v1/foo/all \
  --header 'Content-Type: application/json' \
  --data '{
      "third_party_url": "http://www.google.com"
  }'
```
Response sample:
```
raw response with 3rd Party API response as String
``` 
### Swagger
#### API documentation end-point
Swagger documentation pages with exposed API end-points - URL sample:
```
TBC
```

## Docker
TBC


## Testing
### Unit tests
#### execute unit test cases
Unit test cases are included as part of each .rs file.

You can run one by one from IDE or you also can run the whole unit test suite from command line:
```
cargo unit-test-only
```
**important**: this is a custom alias based on **cargo xtask** project configurations.
More details about how to use aliases at documentation section


### Integration tests
#### execute integration test cases
Integration test cases are included at **/tests** folder.

You can run one by one from IDE or you also can run the whole integration test suite from command line:
```
cargo integration-test-only
```
**important**: this is a custom alias based on **cargo xtask** project configurations.
More details about how to use aliases at documentation section


### Coverage
#### CI report (lcov format)
```
cargo coverage
```
**important**: this is a custom alias based on **cargo xtask** project configurations.
More details about how to use aliases at documentation section
#### DEV report (HTML format)
```
cargo coverage-dev
```
**important**: this is a custom alias based on **cargo xtask** project configurations.
More details about how to use aliases at documentation section


## Documentation
[TBC](TBC)
