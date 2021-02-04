Gives entries present in both lists.
[:package:](https://www.npmjs.com/package/@extra-lists/intersection)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/intersection)
[:vhs:](https://asciinema.org/a/340764)
[:moon:](https://www.npmjs.com/package/@extra-lists/intersection.min)
[:scroll:](https://unpkg.com/@extra-lists/intersection/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
lists.intersection(x, y, [fc]);
// x:  lists
// y:  another lists
// fc: combine function (a, b)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'c', 'e'], [20, 30, 50]];
lists.intersection(x, y).map(c => [...c]);
// [ [ 'b', 'c' ], [ 2, 3 ] ]

lists.intersection(x, y, (a, b) => b).map(c => [...c]);
// [ [ 'b', 'c' ], [ 20, 30 ] ]
```

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[intersection]: https://github.com/nodef/extra-lists/wiki/intersection
[union]: https://github.com/nodef/extra-lists/wiki/union
[difference]: https://github.com/nodef/extra-lists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-lists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-lists/wiki/isDisjoint
