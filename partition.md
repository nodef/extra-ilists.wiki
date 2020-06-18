Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
lists.partition(x, ft);
// x:  lists
// ft: test function (v, k, x)
// --> [satisfies, doesnt]
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.partition(x, v => v % 2 == 0).map(x => [...x]);
// [ [ [ 'b', 2 ], [ 'd', 4 ] ], [ [ 'a', 1 ], [ 'c', 3 ] ] ]

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
lists.partition(x, v => v % 2 == 1).map(x => [...x]);
// [ [ [ 'a', 1 ], [ 'c', 3 ], [ 'e', 5 ] ], [ [ 'b', 2 ], [ 'd', 4 ] ] ]
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-lists/wiki/partition
[partitionAs]: https://github.com/nodef/extra-lists/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/340381
[:running:]: https://npm.runkit.com/@extra-lists/partition
[:package:]: https://www.npmjs.com/package/@extra-lists/partition
[:moon:]: https://www.npmjs.com/package/@extra-lists/partition.min
[:ledger:]: https://unpkg.com/@extra-lists/partition/
