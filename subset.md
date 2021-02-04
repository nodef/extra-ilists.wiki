Picks an arbitrary submap.
[:package:](https://www.npmjs.com/package/@extra-lists/subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/subset)
[:vhs:](https://asciinema.org/a/341139)
[:moon:](https://www.npmjs.com/package/@extra-lists/subset.min)
[:scroll:](https://unpkg.com/@extra-lists/subset/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
lists.subset(x, [n], [r]);
// x: lists
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
lists.subset(x).map(c => [...c]);
// [ [ 'b', 'c' ], [ 2, 3 ] ]

lists.subset(x, 3, 0.3).map(c => [...c]);
// [ [ 'a', 'b', 'd' ], [ 1, 2, 4 ] ]

lists.subset(x, 2, 0.3).map(c => [...c]);
// [ [ 'b', 'd' ], [ 2, 4 ] ]
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[subset]: https://github.com/nodef/extra-lists/wiki/subset
[subsets]: https://github.com/nodef/extra-lists/wiki/subsets
[isSubset]: https://github.com/nodef/extra-lists/wiki/isSubset
