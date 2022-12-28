Check if ilists has a subset.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function hasSubset(x, y, fc, fm)
// x:  ilists
// y:  search subset
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'd'], [2, 4]];
xilists.hasSubset(x, y);
// → true

var y = [['b', 'd'], [-2, -4]];
xilists.hasSubset(x, y);
// → false

xilists.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → true

xilists.hasSubset(x, y, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[has]: https://github.com/nodef/extra-ilists/wiki/has
[hasValue]: https://github.com/nodef/extra-ilists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ilists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ilists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-ilists/wiki/hasPath
[randomSubset]: https://github.com/nodef/extra-ilists/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-ilists/wiki/subsets
