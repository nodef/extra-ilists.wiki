Compares two lists.
[:package:](https://www.npmjs.com/package/@extra-lists/compare)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/compare)
[:vhs:](https://asciinema.org/a/340746)
[:moon:](https://www.npmjs.com/package/@extra-lists/compare.min)
[:scroll:](https://unpkg.com/@extra-lists/compare/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [compare], [isEqual].

<br>

```javascript
lists.compare(x, y, [fc], [fm]);
// x:  lists
// y:  another lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → x=y: 0, otherwise: -ve/+ve
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
var y = [['a', 'b', 'c'], [1, 2, 3]];
lists.compare(x, y);
// -1

var y = [['a', 'b'], [1, 2]];
lists.compare(x, y);
// 0

var y = [['a', 'b'], [1, -2]];
lists.compare(x, y);
// 1

lists.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 0

lists.compare(x, y, null, v => Math.abs(v));
// 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[compare]: https://github.com/nodef/extra-lists/wiki/compare
[isEqual]: https://github.com/nodef/extra-lists/wiki/isEqual
