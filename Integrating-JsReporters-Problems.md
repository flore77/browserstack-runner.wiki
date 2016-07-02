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

JZ: Use ` > ` (space in front and after) as the suite name splitting token, instead of just `>` (no spaces).

## 2
### Mocha version 2.4.5

* File: `test/browser/index.js`
* Number of tests: `19`, it could be 22 or 23 ?!?
* Number of passed tests: `18`
* Number of failed: `5 (technically only 4, but one of them is displayed twice ?!?)`
* Other files - tests/passed/failed: large.html - 62/60/2, opts.html - 5/2/3

The problem is with `tests in which the done callback is called multiple times`, for this type of tests, Mocha emits on "test end" a passing test, but then when the done callback is called again, Mocha will fire only the `fail` event without firing again the "test end" event (which quite make sense).

So, Mocha's html reporter displays the tests as passing and then if the done cb is called again will display the same test as a failed test, so we will finish in the output with the same test 2 times.

What is pretty weird, by calling also the Mocha's [default reporter](https://github.com/browserstack/browserstack-runner/blob/d14d04801fabb34bbd6a518fb6638b73356cdac5/lib/_patch/mocha-plugin.js#L26), and setting its [prototype](https://github.com/browserstack/browserstack-runner/blob/d14d04801fabb34bbd6a518fb6638b73356cdac5/lib/_patch/mocha-plugin.js#L70), by counting the tests emitted on "test end", the count is 23, and this seems ok-ish, what I mean there are all the test passed + failed, even a test has also passed as also failed.  

### Solution

JZ: Sounds like this testsuite is a mess and not representative of real testsuites? Can we work around that somehow? Or replace this suite with another using the same Mocha version?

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

JZ: Any idea how different Jasmine1 is? Could we expand our adapter to support Jasmine1? If that would be a lot of effort, can we find numbers for Jasmine1 usage? (from http://npm-stat.com/ or http://www.npm-stats.com/ ). If Jasmine1 isn't really used anymore, we could suggest to drop support for it, along with a README update to make it clear which framework versions are supported (something we should do anyway).

## 5 - optional repo
### QUnit version 1.0.0

Apparently `QUnit.config.modules` does not exists in this version and our [adapter](https://github.com/js-reporters/js-reporters/blob/f54516625df3109b836f47db8d838a9205882719/lib/adapters/QUnitAdapter.js#L62-L76) relies heavily on it. I checked the [change log](https://github.com/jquery/qunit/blob/master/History.md) of QUnit and the the first version in which I found something about it is 1.16.0, with `Core: Rename config.module to config.moduleFilter`, but I thing it is something different, because it is called `module` not `modules`. Also they are not expected to write something about it in the  `Change log`, because `QUnit.config.modules` it something internal.

### Solution

JZ: We should not bother with QUnit 1.0.0 support. There's 1.x versions compatible with 1.0.0 testsuites that work fine with js-reporters. I suggest document which minimum QUnit version browserstack-runner (via js-reporters) can support and be done with it.

## 6 - optional repo
### Mocha version 1.21.5

* Test file: `test/browser/large.html`
* Number of tests: `62`
* Number of passed tests: `60`
* Number of failed tests: `2`
* Other files - tests/passed/failed: index.html - 16/15/1, opts.html - 5/2/3

Our adapter is working well, their adapter has o bug or something, for this file it returns 63 tests, of which 3 failed.

### Solution

JZ: Can we adjust their "tests" to accept the correct output of the js-reporters adapter?