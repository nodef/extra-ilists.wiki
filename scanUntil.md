Finds key of first entry not passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
lists.scanUntil(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 2]];
entries.scanUntil(x, v => v % 2 === 0);
// 'b'                       ^

entries.scanUntil(x, v => v % 8 === 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/scan-until
[:package:]: https://www.npmjs.com/package/@extra-entries/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-entries/scan-until.min
[:ledger:]: https://unpkg.com/@extra-entries/scan-until/
[scanWhile]: https://github.com/nodef/extra-entries/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-entries/wiki/scanUntil
[:vhs:]: https://asciinema.org/a/340388
[:running:]: https://npm.runkit.com/@extra-lists/scan-until
[:package:]: https://www.npmjs.com/package/@extra-lists/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-lists/scan-until.min
[:ledger:]: https://unpkg.com/@extra-lists/scan-until/
