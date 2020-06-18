Finds keys with given value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

```javascript
lists.searchValueAll(x, v, [fc], [fm]);
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', -2], ['c', 3], ['d', 2], ['e', 5]];
[...entries.searchValueAll(x, 2)];
// [ 'd' ]                                ^

[...entries.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 'b', 'd' ]      ^                    ^

[...entries.searchValueAll(x, 2, null, v => Math.abs(v))];
// [ 'b', 'd' ]      ^                    ^
```

### references

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/search-value-all
[:package:]: https://www.npmjs.com/package/@extra-entries/search-value-all
[:moon:]: https://www.npmjs.com/package/@extra-entries/search-value-all.min
[:ledger:]: https://unpkg.com/@extra-entries/search-value-all/
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-entries/wiki/searchValueAll
[search]: https://github.com/nodef/extra-entries/wiki/search
[:vhs:]: https://asciinema.org/a/340393
[:running:]: https://npm.runkit.com/@extra-lists/search-value-all
[:package:]: https://www.npmjs.com/package/@extra-lists/search-value-all
[:moon:]: https://www.npmjs.com/package/@extra-lists/search-value-all.min
[:ledger:]: https://unpkg.com/@extra-lists/search-value-all/
