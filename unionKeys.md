Gives keys present in any lists.
[:package:](https://www.npmjs.com/package/@extra-lists/union-keys)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/union-keys)
[:vhs:](https://asciinema.org/a/340807)
[:moon:](https://www.npmjs.com/package/@extra-lists/union-keys.min)
[:scroll:](https://unpkg.com/@extra-lists/union-keys/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [unionKeys], [intersectionKeys].

<br>

```javascript
lists.unionKeys(...xs);
// xs: n lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'c', 'e'], [20, 30, 50]];
lists.unionKeys(x, y);
// Set(5) { 'a', 'b', 'c', 'd', 'e' }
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

[unionKeys]: https://github.com/nodef/extra-lists/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-lists/wiki/intersectionKeys
