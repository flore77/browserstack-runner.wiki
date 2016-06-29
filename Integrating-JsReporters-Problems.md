# Integrating JsReporters Problems

In the following I will explain for each test in [external-tests.js](https://github.com/flore77/browserstack-runner/blob/master/tests/external-tests.js) which are the problems, if there are any.

### Problem 1 - QUnit version 1.21.0

Our adapter is working well, but it does not return the real amount of tests, which is 133 and our adapter is returning 132.

This is happening, because their exists a test with:
* moduleName: `<script id='qunit-unescaped-module'>'module';</script>`
* testName: `<script id='qunit-unescaped-test'>'test';</script>`

In order for our adapter to build the proper structure with nested modules, which names are separated through the delim `>`, so when we are [tokenizing](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L92), we will end up with a wrong suite name, which will no [match](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L109), so this suite (with all its test) will not be added in our recursive structure. 

### Solution 1
TBD

