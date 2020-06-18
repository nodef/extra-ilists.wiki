Gives keys present in any lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [unionKeys], [intersectionKeys].

```javascript
lists.unionKeys(...xs);
// xs: n lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
var y = [['b', 20], ['c', 30], ['e', 50]];
entries.unionKeys(x, y);
// Set(5) { 'a', 'b', 'c', 'd', 'e' }
```

### references

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[:running:]: https://npm.runkit.com/@extra-entries/union-keys
[:package:]: https://www.npmjs.com/package/@extra-entries/union-keys
[:moon:]: https://www.npmjs.com/package/@extra-entries/union-keys.min
[:ledger:]: https://unpkg.com/@extra-entries/union-keys/
[unionKeys]: https://github.com/nodef/extra-entries/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-entries/wiki/intersectionKeys
[:vhs:]: https://asciinema.org/a/340405
[:running:]: https://npm.runkit.com/@extra-lists/union-keys
[:package:]: https://www.npmjs.com/package/@extra-lists/union-keys
[:moon:]: https://www.npmjs.com/package/@extra-lists/union-keys.min
[:ledger:]: https://unpkg.com/@extra-lists/union-keys/
