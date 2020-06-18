Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
lists.partitionAs(x, [fm]);
// x:  lists
// fm: map function (v, k, x)
// --> Map {key => values}
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
entries.partitionAs(x, v => v % 2 == 0);
// Map(2) {
//   false => Map(2) { 'a' => 1, 'c' => 3 },
//   true => Map(2) { 'b' => 2, 'd' => 4 }
// }

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]];
entries.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => Map(2) { 'a' => 1, 'd' => 4 },
//   2 => Map(2) { 'b' => 2, 'e' => 5 },
//   0 => Map(1) { 'c' => 3 }
// }
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-entries/partition-as
[:package:]: https://www.npmjs.com/package/@extra-entries/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-entries/partition-as.min
[:ledger:]: https://unpkg.com/@extra-entries/partition-as/
[partition]: https://github.com/nodef/extra-entries/wiki/partition
[partitionAs]: https://github.com/nodef/extra-entries/wiki/partitionAs
[:vhs:]: https://asciinema.org/a/340382
[:running:]: https://npm.runkit.com/@extra-lists/partition-as
[:package:]: https://www.npmjs.com/package/@extra-lists/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-lists/partition-as.min
[:ledger:]: https://unpkg.com/@extra-lists/partition-as/
