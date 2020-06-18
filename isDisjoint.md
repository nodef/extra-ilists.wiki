Checks if lists have no common keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
lists.isDisjoint(x, y);
// x: lists
// y: another lists
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3]];
var x = [[], []];
var y = [['c', 3], ['d', 4]];
lists.isDisjoint(x, y);
// false

var x = [[], []];
var y = [['d', 4]];
lists.isDisjoint(x, y);
// true
```

### references

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[union]: https://github.com/nodef/extra-lists/wiki/union
[intersection]: https://github.com/nodef/extra-lists/wiki/intersection
[difference]: https://github.com/nodef/extra-lists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-lists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-lists/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/340366
[:running:]: https://npm.runkit.com/@extra-lists/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-lists/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-disjoint.min
[:ledger:]: https://unpkg.com/@extra-lists/is-disjoint/
