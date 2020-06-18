Gives entries of lists not present in another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [difference], [difference$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
lists.difference(x, y);
// x: lists
// y: another lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]];
var y = [['b', 2], ['d', 4]];
[...entries.difference(x, y)];
// [ [ 'a', 1 ], [ 'c', 3 ], [ 'e', 5 ] ]

var y = [['b', -2], ['d', -4]];
[...entries.difference(x, y)];
// [ [ 'a', 1 ], [ 'c', 3 ], [ 'e', 5 ] ]
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-entries/difference
[:package:]: https://www.npmjs.com/package/@extra-entries/difference
[:moon:]: https://www.npmjs.com/package/@extra-entries/difference.min
[:ledger:]: https://unpkg.com/@extra-entries/difference/
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[difference$]: https://github.com/nodef/extra-entries/wiki/difference$
[union]: https://github.com/nodef/extra-entries/wiki/union
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/340347
[:running:]: https://npm.runkit.com/@extra-lists/difference
[:package:]: https://www.npmjs.com/package/@extra-lists/difference
[:moon:]: https://www.npmjs.com/package/@extra-lists/difference.min
[:ledger:]: https://unpkg.com/@extra-lists/difference/
