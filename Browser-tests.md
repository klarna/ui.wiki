## Running the tests in different browsers

### Prerequisites

First install the required npm packages.
```sh
npm install karma-chrome-launcher \
            karma-firefox-launcher \
            karma-ie-launcher \
            karma-safari-launcher \
            karma-webdriver-launcher
```

### Run the tests on OS X
```sh
BROWSER=PhantomJS,Chrome,Safari,Firefox npm test
```

### Run the tests on Windows
```sh
BROWSER=PhantomJS,Chrome,Firefox npm test
```