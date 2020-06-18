Lists all possible submaps. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
lists.submaps(x, [n]);
// x: lists
// n: number of entries (-1 => any)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2]];
[...entries.submaps(x)].map(a => [...a]);
// [ [], [ [ 'a', 1 ] ], [ [ 'b', 2 ] ], [ [ 'a', 1 ], [ 'b', 2 ] ] ]

var x = [['a', 1], ['b', 2], ['c', 3]];
[...entries.submaps(x)].map(a => [...a]);
// [
//   [],
//   [ [ 'a', 1 ] ],
//   [ [ 'b', 2 ] ],
//   [ [ 'a', 1 ], [ 'b', 2 ] ],
//   [ [ 'c', 3 ] ],
//   [ [ 'a', 1 ], [ 'c', 3 ] ],
//   [ [ 'b', 2 ], [ 'c', 3 ] ],
//   [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[:running:]: https://npm.runkit.com/@extra-entries/submaps
[:package:]: https://www.npmjs.com/package/@extra-entries/submaps
[:moon:]: https://www.npmjs.com/package/@extra-entries/submaps.min
[:ledger:]: https://unpkg.com/@extra-entries/submaps/
[subobject]: https://github.com/nodef/extra-entries/wiki/subobject
[subobjects]: https://github.com/nodef/extra-entries/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-entries/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/340399
[:running:]: https://npm.runkit.com/@extra-lists/submaps
[:package:]: https://www.npmjs.com/package/@extra-lists/submaps
[:moon:]: https://www.npmjs.com/package/@extra-lists/submaps.min
[:ledger:]: https://unpkg.com/@extra-lists/submaps/
