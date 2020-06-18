Picks an arbitrary submap. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
lists.submap(x, [n], [r]);
// x: lists
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
[...entries.submap(x)];
// [ [ 'a', 1 ], [ 'd', 4 ] ]

[...entries.submap(x, 3, 0.3)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'd', 4 ] ]

[...entries.submap(x, 2, 0.3)];
// [ [ 'b', 2 ], [ 'd', 4 ] ]
```

### references

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[:running:]: https://npm.runkit.com/@extra-entries/submap
[:package:]: https://www.npmjs.com/package/@extra-entries/submap
[:moon:]: https://www.npmjs.com/package/@extra-entries/submap.min
[:ledger:]: https://unpkg.com/@extra-entries/submap/
[subobject]: https://github.com/nodef/extra-entries/wiki/subobject
[subobjects]: https://github.com/nodef/extra-entries/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-entries/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/340398
[:running:]: https://npm.runkit.com/@extra-lists/submap
[:package:]: https://www.npmjs.com/package/@extra-lists/submap
[:moon:]: https://www.npmjs.com/package/@extra-lists/submap.min
[:ledger:]: https://unpkg.com/@extra-lists/submap/
