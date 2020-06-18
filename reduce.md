Reduces values to a single value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
lists.reduce(x, fr, [acc]);
// x:   lists
// fr:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
lists.reduce(x, (acc, v) => acc+v);
// 10

lists.reduce(x, (acc, v) => acc+v, 100);
// 110
```

### references

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)

[map]: https://github.com/nodef/extra-lists/wiki/map
[reduce]: https://github.com/nodef/extra-lists/wiki/reduce
[filter]: https://github.com/nodef/extra-lists/wiki/filter
[filterAt]: https://github.com/nodef/extra-lists/wiki/filterAt
[reject]: https://github.com/nodef/extra-lists/wiki/reject
[rejectAt]: https://github.com/nodef/extra-lists/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/340384
[:running:]: https://npm.runkit.com/@extra-lists/reduce
[:package:]: https://www.npmjs.com/package/@extra-lists/reduce
[:moon:]: https://www.npmjs.com/package/@extra-lists/reduce.min
[:ledger:]: https://unpkg.com/@extra-lists/reduce/
