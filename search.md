Finds key of an entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
lists.search(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 2]];
entries.search(x, v => v === 2);
// 'b'                       ^

entries.search(x, v => v === 4);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-entries/search
[:package:]: https://www.npmjs.com/package/@extra-entries/search
[:moon:]: https://www.npmjs.com/package/@extra-entries/search.min
[:ledger:]: https://unpkg.com/@extra-entries/search/
[search]: https://github.com/nodef/extra-entries/wiki/search
[searchAll]: https://github.com/nodef/extra-entries/wiki/searchAll
[find]: https://github.com/nodef/extra-entries/wiki/find
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[:vhs:]: https://asciinema.org/a/340390
[:running:]: https://npm.runkit.com/@extra-lists/search
[:package:]: https://www.npmjs.com/package/@extra-lists/search
[:moon:]: https://www.npmjs.com/package/@extra-lists/search.min
[:ledger:]: https://unpkg.com/@extra-lists/search/
