Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [partition], [partitionAs].

<br>

```javascript
lists.partitionAs(x, [fm]);
// x:  lists
// fm: map function (v, k, x)
// --> Map {key => values}
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.partitionAs(x, v => v % 2 == 0);
// Map(2) {
//   false => [ [ 'a', 'c' ], [ 1, 3 ] ],
//   true => [ [ 'b', 'd' ], [ 2, 4 ] ]
// }

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
lists.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => [ [ 'a', 'd' ], [ 1, 4 ] ],
//   2 => [ [ 'b', 'e' ], [ 2, 5 ] ],
//   0 => [ [ 'c' ], [ 3 ] ]
// }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-lists/wiki/partition
[partitionAs]: https://github.com/nodef/extra-lists/wiki/partitionAs
[:running:]: https://npm.runkit.com/@extra-lists/partition-as
[:package:]: https://www.npmjs.com/package/@extra-lists/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-lists/partition-as.min
[:ledger:]: https://unpkg.com/@extra-lists/partition-as/
[:vhs:]: https://asciinema.org/a/340783
