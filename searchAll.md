Finds keys of entries passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

```javascript
lists.searchAll(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', -2]];
[...entries.searchAll(x, v => v === 2)];
// [ 'b' ]           ^

[...entries.searchAll(x, v => Math.abs(v) === 2)];
// [ 'b', 'd' ]      ^                   ^
```

### references

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/search-all
[:package:]: https://www.npmjs.com/package/@extra-entries/search-all
[:moon:]: https://www.npmjs.com/package/@extra-entries/search-all.min
[:ledger:]: https://unpkg.com/@extra-entries/search-all/
[search]: https://github.com/nodef/extra-entries/wiki/search
[searchAll]: https://github.com/nodef/extra-entries/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[:vhs:]: https://asciinema.org/a/340391
[:running:]: https://npm.runkit.com/@extra-lists/search-all
[:package:]: https://www.npmjs.com/package/@extra-lists/search-all
[:moon:]: https://www.npmjs.com/package/@extra-lists/search-all.min
[:ledger:]: https://unpkg.com/@extra-lists/search-all/
