Check if ilists have no common keys.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function isDisjoint(x, y)
// x: ilists
// y: another ilists
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var x = [['c', 'd'], [3, 4]];
xilists.isDisjoint(x, y);
// → false

var x = [['d'], [4]];
xilists.isDisjoint(x, y);
// → true
```

<br>
<br>


## References

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)


[union]: https://github.com/nodef/extra-ilists/wiki/union
[intersection]: https://github.com/nodef/extra-ilists/wiki/intersection
[difference]: https://github.com/nodef/extra-ilists/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-ilists/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ilists/wiki/isDisjoint
