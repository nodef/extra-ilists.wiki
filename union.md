Gives lists present in any lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [union], [union$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
lists.union(x, y, [fc]);
// x:  lists
// y:  another lists
// fc: combine function (a, b)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
var y = [['b', 20], ['c', 30], ['d', 40]];
[...entries.union(x, y)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ], [ 'd', 40 ] ]

[...entries.union(x, y, (a, b) => b)];
// [ [ 'a', 1 ], [ 'b', 20 ], [ 'c', 30 ], [ 'd', 40 ] ]
```

### references

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[:running:]: https://npm.runkit.com/@extra-entries/union
[:package:]: https://www.npmjs.com/package/@extra-entries/union
[:moon:]: https://www.npmjs.com/package/@extra-entries/union.min
[:ledger:]: https://unpkg.com/@extra-entries/union/
[union]: https://github.com/nodef/extra-entries/wiki/union
[union$]: https://github.com/nodef/extra-entries/wiki/union$
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/340404
[:running:]: https://npm.runkit.com/@extra-lists/union
[:package:]: https://www.npmjs.com/package/@extra-lists/union
[:moon:]: https://www.npmjs.com/package/@extra-lists/union.min
[:ledger:]: https://unpkg.com/@extra-lists/union/
