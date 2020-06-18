Finds a value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
lists.find(x, ft);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
entries.find(x, v => v % 2 === 0);
// 2                             ^

entries.find(x, v => v % 8 === 0);
// undefined
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[:running:]: https://npm.runkit.com/@extra-entries/find
[:package:]: https://www.npmjs.com/package/@extra-entries/find
[:moon:]: https://www.npmjs.com/package/@extra-entries/find.min
[:ledger:]: https://unpkg.com/@extra-entries/find/
[find]: https://github.com/nodef/extra-entries/wiki/find
[findAll]: https://github.com/nodef/extra-entries/wiki/findAll
[search]: https://github.com/nodef/extra-entries/wiki/search
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[:vhs:]: https://asciinema.org/a/340354
[:running:]: https://npm.runkit.com/@extra-lists/find
[:package:]: https://www.npmjs.com/package/@extra-lists/find
[:moon:]: https://www.npmjs.com/package/@extra-lists/find.min
[:ledger:]: https://unpkg.com/@extra-lists/find/
