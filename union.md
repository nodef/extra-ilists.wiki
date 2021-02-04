Gives lists present in any lists.
[:package:](https://www.npmjs.com/package/@extra-lists/union)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/union)
[:vhs:](https://asciinema.org/a/340806)
[:moon:](https://www.npmjs.com/package/@extra-lists/union.min)
[:scroll:](https://unpkg.com/@extra-lists/union/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
lists.union(x, y, [fc]);
// x:  lists
// y:  another lists
// fc: combine function (a, b)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var y = [['b', 'c', 'd'], [20, 30, 40]];
lists.union(x, y).map(v => [...v]);
// [ [ 'a', 'b', 'c', 'd' ], [ 1, 2, 3, 40 ] ]

lists.union(x, y, (a, b) => b).map(v => [...v]);
// [ [ 'a', 'b', 'c', 'd' ], [ 1, 20, 30, 40 ] ]
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[union]: https://github.com/nodef/extra-lists/wiki/union
[intersection]: https://github.com/nodef/extra-lists/wiki/intersection
[difference]: https://github.com/nodef/extra-lists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-lists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-lists/wiki/isDisjoint
