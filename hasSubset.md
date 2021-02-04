Checks if lists has a subset.
[:package:](https://www.npmjs.com/package/@extra-lists/has-subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/has-subset)
[:vhs:](https://asciinema.org/a/343734)
[:moon:](https://www.npmjs.com/package/@extra-lists/has-subset.min)
[:scroll:](https://unpkg.com/@extra-lists/has-subset/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [subset], [subsets], [hasSubset].

<br>

```javascript
lists.hasSubset(x, y, [fc], [fm]);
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

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[has]: https://github.com/nodef/extra-lists/wiki/has
[hasValue]: https://github.com/nodef/extra-lists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-lists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-lists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-lists/wiki/hasPath
[subset]: https://github.com/nodef/extra-lists/wiki/subset
[subsets]: https://github.com/nodef/extra-lists/wiki/subsets
