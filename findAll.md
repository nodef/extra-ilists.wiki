Finds values passing a test.
[:package:](https://www.npmjs.com/package/@extra-lists/find-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/find-all)
[:vhs:](https://asciinema.org/a/340757)
[:moon:](https://www.npmjs.com/package/@extra-lists/find-all.min)
[:scroll:](https://unpkg.com/@extra-lists/find-all/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
lists.findAll(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3,  4]];
[...lists.findAll(x, v => v % 2 === 0)];
// [ 2, 4 ]                      ^                   ^

[...lists.findAll(x, v => v % 8 === 0)];
// []
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[find]: https://github.com/nodef/extra-lists/wiki/find
[findAll]: https://github.com/nodef/extra-lists/wiki/findAll
[search]: https://github.com/nodef/extra-lists/wiki/search
[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
