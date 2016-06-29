# Integrating JsReporters Problems

In the following I will explain for each test in [external-tests.js](https://github.com/flore77/browserstack-runner/blob/master/tests/external-tests.js) which are the problems, if there are any.

## 1
### QUnit version 1.21.0

Our adapter is working well, but it does not return the real amount of tests, which is 133 and our adapter is returning 132.

This is happening, because their exists a test with:
* moduleName: `<script id='qunit-unescaped-module'>'module';</script>`
* testName: `<script id='qunit-unescaped-test'>'test';</script>`

In order for our adapter to build the proper structure with nested modules, which names are separated through the delim `>`, so when we are [tokenizing](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L92), we will end up with a wrong suite name, which will no [match](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L109), so this suite (with all its test) will not be added in our recursive structure. 

### Solution
TBD

## 2
### Mocha version 2.4.5

TBD

### Solution
TBD

## 3
### Spine version 1.6.2
Test framework: Jasmine2

Yeah!! Everything is ok!!

### Solution

Built a really good adapter :))

## 4

### Spine version 1.0.0
Test framework: Jasmine1

JsReporters currently has no adapter for Jasmine1.

### Solution
TBD

## 5 - optional repo
### QUnit version 1.0.0

Apparently `QUnit.config.modules` does not exists in this version and our [adapter](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L62-L76) relies heavily on it. I checked the [change log](https://github.com/jquery/qunit/blob/master/History.md) of QUnit and the the first version in which I found something about it is 1.16.0, with `Core: Rename config.module to config.moduleFilter`, but I thing it is something different, because it is called `module` not `modules`. Also they are not expected to write something about it in the  `Change log`, because `QUnit.config.modules` it something internal.

### Solution

TBD

## 6 - optional repo
### Mocha version 1.21.5
TBD

### Solution

TBD