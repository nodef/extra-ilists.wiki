Lists all possible subsets.
[:package:](https://www.npmjs.com/package/@extra-lists/subsets)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/subsets)
[:vhs:](https://asciinema.org/a/341140)
[:moon:](https://www.npmjs.com/package/@extra-lists/subsets.min)
[:scroll:](https://unpkg.com/@extra-lists/subsets/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
lists.subsets(x, [n]);
// x: lists
// n: number of entries (-1 => any)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
[...lists.subsets(x)].map(a => [[...a[0]], [...a[1]]]);
// [
//   [ [], [] ],
//   [ [ 'a' ], [ 1 ] ],
//   [ [ 'b' ], [ 2 ] ],
//   [ [ 'a', 'b' ], [ 1, 2 ] ]
// ]

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...lists.subsets(x)].map(a => [[...a[0]], [...a[1]]]);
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

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[subset]: https://github.com/nodef/extra-lists/wiki/subset
[subsets]: https://github.com/nodef/extra-lists/wiki/subsets
[isSubset]: https://github.com/nodef/extra-lists/wiki/isSubset
