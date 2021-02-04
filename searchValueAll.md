Finds keys with given value.
[:package:](https://www.npmjs.com/package/@extra-lists/search-value-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/search-value-all)
[:vhs:](https://asciinema.org/a/340795)
[:moon:](https://www.npmjs.com/package/@extra-lists/search-value-all.min)
[:scroll:](https://unpkg.com/@extra-lists/search-value-all/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
lists.searchValueAll(x, v, [fc], [fm]);
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, -2, 3, 2, 5]];
[...lists.searchValueAll(x, 2)];
// [ 'd' ]                                ^

[...lists.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 'b', 'd' ]      ^                    ^

[...lists.searchValueAll(x, 2, null, v => Math.abs(v))];
// [ 'b', 'd' ]      ^                    ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-lists/wiki/searchValueAll
[search]: https://github.com/nodef/extra-lists/wiki/search
