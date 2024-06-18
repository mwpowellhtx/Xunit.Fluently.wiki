## Roadmap

Although we cannot promise exactly when these goals will be pursued, we evaluate such efforts on the basis of permitted time, suggested opportunity, and, necessarily, dictated requirement, and prioritize accordingly.

Again, to reiterate, [_Pull Requests_](../../pulls) are welcome especially if you would like to see the support happen sooner than later. Short of that, feel free to [_chime in_](../../discussions/new/choose), or to [_submit a request_](../../issues/new).

- [ ] There is an open *xUnit.net* issue to [_add single precision float support_](https://github.com/xunit/xunit/issues/1984). For the time being, actually, that is less critical for us in the current iteration paths, however, should that happen, then we can update for those assertions as well.
- [ ] Ditto ``AssertNotEqual``, or derivative ``Assert`` patterns.
- [ ] Consider [_xUnit.net_](https://github.com/xunit/xunit) ``ISet``, ``Range``, ``Property``, ``Event`` coverage.

### Recent accomplishments

- [x] Updated to include floating point comparisons involving [`double`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types) and [`decimal`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types), in a handful of different form factors.
- [x] Also, added the ability to _functionally access actual values_ for comparison with an _expected_ result.