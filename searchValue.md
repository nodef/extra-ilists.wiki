Finds key with given value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

```javascript
lists.searchValue(x, v, [fc], [fm]);
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', -2], ['c', 3], ['d', 2], ['e', 5]];
entries.searchValue(x, 2);
// 'd'                                            ^

entries.searchValue(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 'b'                       ^

entries.searchValue(x, 2, null, v => Math.abs(v));
// 'b'                       ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/search-value
[:package:]: https://www.npmjs.com/package/@extra-entries/search-value
[:moon:]: https://www.npmjs.com/package/@extra-entries/search-value.min
[:ledger:]: https://unpkg.com/@extra-entries/search-value/
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-entries/wiki/searchValueAll
[search]: https://github.com/nodef/extra-entries/wiki/search
[:vhs:]: https://asciinema.org/a/340392
[:running:]: https://npm.runkit.com/@extra-lists/search-value
[:package:]: https://www.npmjs.com/package/@extra-lists/search-value
[:moon:]: https://www.npmjs.com/package/@extra-lists/search-value.min
[:ledger:]: https://unpkg.com/@extra-lists/search-value/
