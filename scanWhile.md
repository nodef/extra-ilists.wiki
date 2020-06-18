Finds key of first entry not passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
lists.scanWhile(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 2]];
entries.scanWhile(x, v => v % 2 !== 0);
// 'b'                       ^

entries.scanWhile(x, v => v % 8 !== 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/scan-while
[:package:]: https://www.npmjs.com/package/@extra-entries/scan-while
[:moon:]: https://www.npmjs.com/package/@extra-entries/scan-while.min
[:ledger:]: https://unpkg.com/@extra-entries/scan-while/
[scanWhile]: https://github.com/nodef/extra-entries/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-entries/wiki/scanUntil
[:vhs:]: https://asciinema.org/a/340389
[:running:]: https://npm.runkit.com/@extra-lists/scan-while
[:package:]: https://www.npmjs.com/package/@extra-lists/scan-while
[:moon:]: https://www.npmjs.com/package/@extra-lists/scan-while.min
[:ledger:]: https://unpkg.com/@extra-lists/scan-while/
