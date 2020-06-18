Picks an arbitrary submap. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
lists.submap(x, [n], [r]);
// x: lists
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.submap(x).map(c => [...c]);
// [ [ 'a', 1 ], [ 'd', 4 ] ]

lists.submap(x, 3, 0.3).map(c => [...c]);
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'd', 4 ] ]

lists.submap(x, 2, 0.3).map(c => [...c]);
// [ [ 'b', 2 ], [ 'd', 4 ] ]
```

### references

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[subobject]: https://github.com/nodef/extra-lists/wiki/subobject
[subobjects]: https://github.com/nodef/extra-lists/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-lists/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/340398
[:running:]: https://npm.runkit.com/@extra-lists/submap
[:package:]: https://www.npmjs.com/package/@extra-lists/submap
[:moon:]: https://www.npmjs.com/package/@extra-lists/submap.min
[:ledger:]: https://unpkg.com/@extra-lists/submap/
