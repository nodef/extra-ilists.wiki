Gives entries present in both lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [intersection], [intersection$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
lists.intersection(x, y, [fc]);
// x:  lists
// y:  another lists
// fc: combine function (a, b)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
var y = [['b', 20], ['c', 30], ['e', 50]];
[...entries.intersection(x, y)];
// [ [ 'b', 2 ], [ 'c', 3 ] ]

[...entries.intersection(x, y, (a, b) => b)];
// [ [ 'b', 20 ], [ 'c', 30 ] ]
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[:running:]: https://npm.runkit.com/@extra-entries/intersection
[:package:]: https://www.npmjs.com/package/@extra-entries/intersection
[:moon:]: https://www.npmjs.com/package/@extra-entries/intersection.min
[:ledger:]: https://unpkg.com/@extra-entries/intersection/
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[intersection$]: https://github.com/nodef/extra-entries/wiki/intersection$
[union]: https://github.com/nodef/extra-entries/wiki/union
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/340364
[:running:]: https://npm.runkit.com/@extra-lists/intersection
[:package:]: https://www.npmjs.com/package/@extra-lists/intersection
[:moon:]: https://www.npmjs.com/package/@extra-lists/intersection.min
[:ledger:]: https://unpkg.com/@extra-lists/intersection/
