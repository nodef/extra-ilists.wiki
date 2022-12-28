Transform values of entries.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function map(x, fm)
// x:  ilists
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xilists.map(x, v => v * 2);
// → [ [ 'a', 'b', 'c', 'd' ], [ 2, 4, 6, 8 ] ]
```

<br>
<br>


## References

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)


[map]: https://github.com/nodef/extra-ilists/wiki/map
[reduce]: https://github.com/nodef/extra-ilists/wiki/reduce
[filter]: https://github.com/nodef/extra-ilists/wiki/filter
[filterAt]: https://github.com/nodef/extra-ilists/wiki/filterAt
[reject]: https://github.com/nodef/extra-ilists/wiki/reject
[rejectAt]: https://github.com/nodef/extra-ilists/wiki/rejectAt
