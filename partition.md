Segregates values by test result.
[:package:](https://www.npmjs.com/package/@extra-lists/partition)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/partition)
[:vhs:](https://asciinema.org/a/340782)
[:moon:](https://www.npmjs.com/package/@extra-lists/partition.min)
[:scroll:](https://unpkg.com/@extra-lists/partition/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [partition], [partitionAs].

<br>

```javascript
lists.partition(x, ft);
// x:  lists
// ft: test function (v, k, x)
// → [satisfies, doesnt]
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.partition(x, v => v % 2 == 0).map(x => [...x]);
// [ [ [ 'b', 'd' ], [ 2, 4 ] ], [ [ 'a', 'c' ], [ 1, 3 ] ] ]

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
lists.partition(x, v => v % 2 == 1).map(x => [...x]);
// [ [ [ 'a', 'c', 'e' ], [ 1, 3, 5 ] ], [ [ 'b', 'd' ], [ 2, 4 ] ] ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-lists/wiki/partition
[partitionAs]: https://github.com/nodef/extra-lists/wiki/partitionAs
