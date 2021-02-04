Finds key with given value.
[:package:](https://www.npmjs.com/package/@extra-lists/search-value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/search-value)
[:vhs:](https://asciinema.org/a/340794)
[:moon:](https://www.npmjs.com/package/@extra-lists/search-value.min)
[:scroll:](https://unpkg.com/@extra-lists/search-value/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
lists.searchValue(x, v, [fc], [fm]);
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, -2, 3, 2, 5]];
lists.searchValue(x, 2);
// 'd'                                            ^

lists.searchValue(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 'b'                       ^

lists.searchValue(x, 2, null, v => Math.abs(v));
// 'b'                       ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-lists/wiki/searchValueAll
[search]: https://github.com/nodef/extra-lists/wiki/search
