Lists all possible submaps. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
lists.submaps(x, [n]);
// x: lists
// n: number of entries (-1 => any)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
[...lists.submaps(x)].map(a => [[...a[0]], [...a[1]]]);
// [
//   [ [], [] ],
//   [ [ 'a' ], [ 1 ] ],
//   [ [ 'b' ], [ 2 ] ],
//   [ [ 'a', 'b' ], [ 1, 2 ] ]
// ]

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...lists.submaps(x)].map(a => [[...a[0]], [...a[1]]]);
// [
//   [ [], [] ],
//   [ [ 'a' ], [ 1 ] ],
//   [ [ 'b' ], [ 2 ] ],
//   [ [ 'a', 'b' ], [ 1, 2 ] ],
//   [ [ 'c' ], [ 3 ] ],
//   [ [ 'a', 'c' ], [ 1, 3 ] ],
//   [ [ 'b', 'c' ], [ 2, 3 ] ],
//   [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[subobject]: https://github.com/nodef/extra-lists/wiki/subobject
[subobjects]: https://github.com/nodef/extra-lists/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-lists/wiki/isSubobject
[:running:]: https://npm.runkit.com/@extra-lists/submaps
[:package:]: https://www.npmjs.com/package/@extra-lists/submaps
[:moon:]: https://www.npmjs.com/package/@extra-lists/submaps.min
[:ledger:]: https://unpkg.com/@extra-lists/submaps/
[:vhs:]: https://asciinema.org/a/340801
