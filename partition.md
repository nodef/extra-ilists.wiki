Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
lists.partition(x, ft);
// x:  lists
// ft: test function (v, k, x)
// --> [satisfies, doesnt]
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
entries.partition(x, v => v % 2 == 0).map(x => [...x]);
// [ [ [ 'b', 2 ], [ 'd', 4 ] ], [ [ 'a', 1 ], [ 'c', 3 ] ] ]

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]];
entries.partition(x, v => v % 2 == 1).map(x => [...x]);
// [ [ [ 'a', 1 ], [ 'c', 3 ], [ 'e', 5 ] ], [ [ 'b', 2 ], [ 'd', 4 ] ] ]
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-entries/partition
[:package:]: https://www.npmjs.com/package/@extra-entries/partition
[:moon:]: https://www.npmjs.com/package/@extra-entries/partition.min
[:ledger:]: https://unpkg.com/@extra-entries/partition/
[partition]: https://github.com/nodef/extra-entries/wiki/partition
[partitionAs]: https://github.com/nodef/extra-entries/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/340381
[:running:]: https://npm.runkit.com/@extra-lists/partition
[:package:]: https://www.npmjs.com/package/@extra-lists/partition
[:moon:]: https://www.npmjs.com/package/@extra-lists/partition.min
[:ledger:]: https://unpkg.com/@extra-lists/partition/
