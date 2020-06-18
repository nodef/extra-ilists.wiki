Checks if lists has a submap. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
lists.isSubmap(x, y, [fc], [fm]);
// x:  lists
// y:  submap?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
var x = [[], []];
var y = [['b', 2], ['d', 4]];
lists.isSubmap(x, y);
// true

var x = [[], []];
var y = [['b', -2], ['d', -4]];
lists.isSubmap(x, y);
// false

lists.isSubmap(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.isSubmap(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[subobject]: https://github.com/nodef/extra-lists/wiki/subobject
[subobjects]: https://github.com/nodef/extra-lists/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-lists/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/340372
[:running:]: https://npm.runkit.com/@extra-lists/is-submap
[:package:]: https://www.npmjs.com/package/@extra-lists/is-submap
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-submap.min
[:ledger:]: https://unpkg.com/@extra-lists/is-submap/
