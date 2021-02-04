Gives entries not present in both lists.
[:package:](https://www.npmjs.com/package/@extra-lists/symmetric-difference)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/symmetric-difference)
[:vhs:](https://asciinema.org/a/340803)
[:moon:](https://www.npmjs.com/package/@extra-lists/symmetric-difference.min)
[:scroll:](https://unpkg.com/@extra-lists/symmetric-difference/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
lists.symmetricDifference(x, y);
// x: lists
// y: another lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['c', 'd', 'e', 'f'], [30, 40, 50, 60]];
lists.symmetricDifference(x, y).map(c => [...c]);
// [ [ 'a', 'b', 'e', 'f' ], [ 1, 2, 50, 60 ] ]

var y = [['d', 'e', 'f'], [40, 50, 60]];
lists.symmetricDifference(x, y).map(c => [...c]);
// [ [ 'a', 'b', 'c', 'e', 'f' ], [ 1, 2, 3, 50, 60 ] ]
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[union]: https://github.com/nodef/extra-lists/wiki/union
[intersection]: https://github.com/nodef/extra-lists/wiki/intersection
[difference]: https://github.com/nodef/extra-lists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-lists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-lists/wiki/isDisjoint
