Pick an arbitrary subset.

> Similar: [randomSubset], [subsets], [isSubset].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  ilists
// n:  number of entries [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xilists.randomSubset(x).map(c => [...c]);
// → [ [ 'b', 'c' ], [ 2, 3 ] ]

xilists.randomSubset(x, 3).map(c => [...c]);
// → [ [ 'a', 'b', 'd' ], [ 1, 2, 4 ] ]

xilists.randomSubset(x, 2).map(c => [...c]);
// → [ [ 'b', 'd' ], [ 2, 4 ] ]
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomSubset]: https://github.com/nodef/extra-ilists/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-ilists/wiki/subsets
[isSubset]: https://github.com/nodef/extra-xilists.wiki/isSubset
