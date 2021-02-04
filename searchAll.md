Finds keys of entries passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
lists.searchAll(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, -2]];
[...lists.searchAll(x, v => v === 2)];
// [ 'b' ]           ^

[...lists.searchAll(x, v => Math.abs(v) === 2)];
// [ 'b', 'd' ]      ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-lists/wiki/search
[searchAll]: https://github.com/nodef/extra-lists/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
[:running:]: https://npm.runkit.com/@extra-lists/search-all
[:package:]: https://www.npmjs.com/package/@extra-lists/search-all
[:moon:]: https://www.npmjs.com/package/@extra-lists/search-all.min
[:ledger:]: https://unpkg.com/@extra-lists/search-all/
[:vhs:]: https://asciinema.org/a/340792
