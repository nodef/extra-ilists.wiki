Gives entries not present in both lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
lists.symmetricDifference(x, y);
// x: lists
// y: another lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
var y = [['c', 30], ['d', 40], ['e', 50], ['f', 60]];
[...entries.symmetricDifference(x, y)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'e', 50 ], [ 'f', 60 ] ]

var y = [['d', 40], ['e', 50], ['f', 60]];
[...entries.symmetricDifference(x, y)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'e', 50 ], [ 'f', 60 ] ]
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-entries/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-entries/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-entries/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-entries/symmetric-difference/
[union]: https://github.com/nodef/extra-entries/wiki/union
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/340401
[:running:]: https://npm.runkit.com/@extra-lists/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-lists/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-lists/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-lists/symmetric-difference/
