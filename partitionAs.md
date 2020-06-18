Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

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
//   false => Map(2) { 'a' => 1, 'c' => 3 },
//   true => Map(2) { 'b' => 2, 'd' => 4 }
// }

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
lists.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => Map(2) { 'a' => 1, 'd' => 4 },
//   2 => Map(2) { 'b' => 2, 'e' => 5 },
//   0 => Map(1) { 'c' => 3 }
// }
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-lists/wiki/partition
[partitionAs]: https://github.com/nodef/extra-lists/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/340382
[:running:]: https://npm.runkit.com/@extra-lists/partition-as
[:package:]: https://www.npmjs.com/package/@extra-lists/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-lists/partition-as.min
[:ledger:]: https://unpkg.com/@extra-lists/partition-as/
