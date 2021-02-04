Finds key of an entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
lists.search(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 2]];
lists.search(x, v => v === 2);
// 'b'                       ^

lists.search(x, v => v === 4);
// undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-lists/wiki/search
[searchAll]: https://github.com/nodef/extra-lists/wiki/searchAll
[find]: https://github.com/nodef/extra-lists/wiki/find
[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
[:running:]: https://npm.runkit.com/@extra-lists/search
[:package:]: https://www.npmjs.com/package/@extra-lists/search
[:moon:]: https://www.npmjs.com/package/@extra-lists/search.min
[:ledger:]: https://unpkg.com/@extra-lists/search/
[:vhs:]: https://asciinema.org/a/340791
