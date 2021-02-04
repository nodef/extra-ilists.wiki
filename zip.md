Combines matching entries from all lists.
[:package:](https://www.npmjs.com/package/@extra-lists/zip)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/zip)
[:vhs:](https://asciinema.org/a/340810)
[:moon:](https://www.npmjs.com/package/@extra-lists/zip.min)
[:scroll:](https://unpkg.com/@extra-lists/zip/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [cartesianProduct], [zip].

<br>

```javascript
lists.zip(xs, [fm], [ft], [vd]);
// xs: n lists
// fm: map function (vs, k)
// ft: till function (dones) (some)
// vd: default value
```

```javascript
const lists = require('extra-lists');
const array = require('extra-array');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var y = [['a', 'b'], [10, 20]];
lists.zip([x, y]).map(c => [...c]);
// [ [ 'a', 'b' ], [ [ 1, 10 ], [ 2, 20 ] ] ] (shortest)

lists.zip([x, y], ([a, b]) => a + b).map(c => [...c]);
// [ [ 'a', 'b' ], [ 11, 22 ] ]

lists.zip([x, y], null, array.some).map(c => [...c]);
// [ [ 'a', 'b' ], [ [ 1, 10 ], [ 2, 20 ] ] ] (shortest)

lists.zip([x, y], null, array.every, 0).map(c => [...c]);
// [ [ 'a', 'b', 'c' ], [ [ 1, 10 ], [ 2, 20 ], [ 3, 0 ] ] ] (longest)
```

<br>
<br>


## References

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip: lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip: sugarjs](https://sugarjs.com/docs/#/Array/zip)

[cartesianProduct]: https://github.com/nodef/extra-lists/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-lists/wiki/zip
