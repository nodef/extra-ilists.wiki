Obtain entries present in any ilists.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function union(x, y, fc)
// x:  ilists
// y:  another ilists
// fc: combine function (a, b)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var y = [['b', 'c', 'd'], [20, 30, 40]];
xilists.union(x, y).map(v => [...v]);
// → [ [ 'a', 'b', 'c', 'd' ], [ 1, 2, 3, 40 ] ]

xilists.union(x, y, (a, b) => b).map(v => [...v]);
// → [ [ 'a', 'b', 'c', 'd' ], [ 1, 20, 30, 40 ] ]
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


[union]: https://github.com/nodef/extra-ilists/wiki/union
[intersection]: https://github.com/nodef/extra-ilists/wiki/intersection
[difference]: https://github.com/nodef/extra-ilists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-ilists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ilists/wiki/isDisjoint
