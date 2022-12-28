Reduce values of entries to a single value.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function reduce(x, fr, acc?)
// x:   ilists
// fr:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xilists.reduce(x, (acc, v) => acc+v);
// → 10

xilists.reduce(x, (acc, v) => acc+v, 100);
// → 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)


[map]: https://github.com/nodef/extra-ilists/wiki/map
[reduce]: https://github.com/nodef/extra-ilists/wiki/reduce
[filter]: https://github.com/nodef/extra-ilists/wiki/filter
[filterAt]: https://github.com/nodef/extra-ilists/wiki/filterAt
[reject]: https://github.com/nodef/extra-ilists/wiki/reject
[rejectAt]: https://github.com/nodef/extra-ilists/wiki/rejectAt
