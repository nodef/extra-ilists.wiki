List all possible subsets.

> Similar: [randomSubset], [subsets], [isSubset].

<br>

```javascript
function subsets(x, n)
// x: ilists
// n: number of entries in each subset [-1 ⇒ any]
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b'], [1, 2]];
[...xilists.subsets(x)].map(a => [[...a[0]], [...a[1]]]);
// → [
// →   [ [], [] ],
// →   [ [ 'a' ], [ 1 ] ],
// →   [ [ 'b' ], [ 2 ] ],
// →   [ [ 'a', 'b' ], [ 1, 2 ] ]
// → ]

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...xilists.subsets(x)].map(a => [[...a[0]], [...a[1]]]);
// → [
// →   [ [], [] ],
// →   [ [ 'a' ], [ 1 ] ],
// →   [ [ 'b' ], [ 2 ] ],
// →   [ [ 'a', 'b' ], [ 1, 2 ] ],
// →   [ [ 'c' ], [ 3 ] ],
// →   [ [ 'a', 'c' ], [ 1, 3 ] ],
// →   [ [ 'b', 'c' ], [ 2, 3 ] ],
// →   [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
// → ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)


[randomSubset]: https://github.com/nodef/extra-ilists/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-ilists/wiki/subsets
[isSubset]: https://github.com/nodef/extra-xilists.wiki/isSubset
