Checks if lists has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subset], [subsets], [isSubset].

```javascript
lists.isSubset(x, y, [fc], [fm]);
// x:  lists
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'd'], [2, 4]];
lists.hasSubset(x, y);
// true

var y = [['b', 'd'], [-2, -4]];
lists.hasSubset(x, y);
// false

lists.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.hasSubset(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[:running:]: https://npm.runkit.com/@extra-lists/is-subset
[:vhs:]: https://asciinema.org/a/341138
[:package:]: https://www.npmjs.com/package/@extra-lists/is-subset
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-subset.min
[:ledger:]: https://unpkg.com/@extra-lists/is-subset/
[subset]: https://github.com/nodef/extra-lists/wiki/subset
[subsets]: https://github.com/nodef/extra-lists/wiki/subsets
[isSubset]: https://github.com/nodef/extra-lists/wiki/isSubset
