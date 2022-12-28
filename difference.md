Obtain entries not present in another ilists.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function difference(x, y)
// x: ilists
// y: another ilists
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
var y = [['b', 'd'], [2, 4]];
xilists.difference(x, y).map(c => [...c]);
// → [ [ 'a', 'c', 'e' ], [ 1, 3, 5 ] ]

var y = [['b', 'd'], [-2, -4]];
xilists.difference(x, y).map(c => [...c]);
// → [ [ 'a', 'c', 'e' ], [ 1, 3, 5 ] ]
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


[difference]: https://github.com/nodef/extra-ilists/wiki/difference
[union]: https://github.com/nodef/extra-ilists/wiki/union
[intersection]: https://github.com/nodef/extra-ilists/wiki/intersection
[symmetricDifference]: https://github.com/nodef/extra-ilists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ilists/wiki/isDisjoint
