## About xUnit.Fluently.net

_xUnit.Fluently.net_ provides a suite of extension methods that make it possible to leverage [_xUnit.net_](https://github.com/xunit/xunit) in a _Fluent_ manner.

NuGet|Project|Description|
|---|---|---|
|![xunit.fluently.assert](https://img.shields.io/nuget/v/xunit.fluently.assert?label=xunit.fluently.assert)|[`xunit.fluently.assert`](../../tree/master/src/xunit.fluently.assert)|Base fluent assertions extending _xUnit_ behavior.|
|![xunit.fluently.assert.exceptionally](https://img.shields.io/nuget/v/xunit.fluently.assert.exceptionally?label=xunit.fluently.assert.exceptionally)|[`xunit.fluently.assert.exceptionally`](../../tree/master/src/xunit.fluently.assert.exceptionally)|Fluent `Exception` oriented extensions.|
|![xunit.fluently.assert.ioly](https://img.shields.io/nuget/v/xunit.fluently.assert.ioly?label=xunit.fluently.assert.ioly)|[`xunit.fluently.assert.ioly`](../../tree/master/src/xunit.fluently.assert.ioly)|I/O based fluent extensions.|
|![xunit.fluently.theoretically](https://img.shields.io/nuget/v/xunit.fluently.theoretically?label=xunit.fluently.theoretically)|[`xunit.fluently.theoretically`](../../tree/master/src/xunit.fluently.theoretically)|_Theory_ based fluent extensions, including the ability to specify sets of theoretical test cases.|
|![xunit.fluently.theoretically.sample](https://img.shields.io/nuget/v/xunit.fluently.theoretically.sample?label=xunit.fluently.theoretically.sample)|[`xunit.fluently.theoretically.sample`](../../tree/master/src/xunit.fluently.theoretically.sample)|Sample use case how demonstrating _Theory_ based fluent extensions.|

At its core, the primary pattern we employ is to perform the appropriate test function and return the anchor actual value involved during that invocation, thus making it possible to string together _Fluent_ assertion sentences involving the anchor subject area.

### Project goals

Our primary goal is to make the _xUnit.net_ experience flow in a more _Fluent_ manner. Although our goals do not necessarily include providing feature parity with _xUnit.net_, we do want to provide as broad a _Fluent_ treatment of the most commonly used use cases, and a handful of esoteric ones as well. We aim to add other use cases as the need, or [_issues_](../../issues), arise.

### Gaps, concerns and pull requests

If you find this project interesting and useful, yet have some concerns, or are interested to cover some gaps, we will consider any and all [_Pull Requests_](../../pulls) addressing those issues based solely on their merits.