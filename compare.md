Compares two entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
entries.compare(x, y, [fc], [fm]);
// x:  entries
// y:  another entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> x=y: 0, otherwise: -ve/+ve
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2]];
var y = [['a', 1], ['b', 2], ['c', 3]];
entries.compare(x, y);
// -1

var y = [['a', 1], ['b', 2]];
entries.compare(x, y);
// 0

var y = [['a', 1], ['b', -2]];
entries.compare(x, y);
// 1

entries.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 0

entries.compare(x, y, null, v => Math.abs(v));
// 0
```

### references

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[compare]: https://github.com/nodef/extra-entries/wiki/compare
[isEqual]: https://github.com/nodef/extra-entries/wiki/isEqual
[:running:]: https://npm.runkit.com/@extra-entries/compare
[:package:]: https://www.npmjs.com/package/@extra-entries/compare
[:moon:]: https://www.npmjs.com/package/@extra-entries/compare.min
[:ledger:]: https://unpkg.com/@extra-entries/compare/
[:vhs:]: https://asciinema.org/a/340343
