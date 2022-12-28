Obtain entries present in both ilists.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function intersection(x, y, fc)
// x:  ilists
// y:  another ilists
// fc: combine function (a, b)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'c', 'e'], [20, 30, 50]];
xilists.intersection(x, y).map(c => [...c]);
// → [ [ 'b', 'c' ], [ 2, 3 ] ]

xilists.intersection(x, y, (a, b) => b).map(c => [...c]);
// → [ [ 'b', 'c' ], [ 20, 30 ] ]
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


[intersection]: https://github.com/nodef/extra-ilists/wiki/intersection
[union]: https://github.com/nodef/extra-ilists/wiki/union
[difference]: https://github.com/nodef/extra-ilists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-ilists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ilists/wiki/isDisjoint
