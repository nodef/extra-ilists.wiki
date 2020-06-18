Checks if lists has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
lists.isValue(x, v, [fc], [fm]);
// x:  lists
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', -3]];
lists.isValue(x, 3);
// false

lists.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.isValue(x, 3, null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[value]: https://github.com/nodef/extra-lists/wiki/value
[values]: https://github.com/nodef/extra-lists/wiki/values
[isValue]: https://github.com/nodef/extra-lists/wiki/isValue
[:vhs:]: https://asciinema.org/a/340373
[:running:]: https://npm.runkit.com/@extra-lists/is-value
[:package:]: https://www.npmjs.com/package/@extra-lists/is-value
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-value.min
[:ledger:]: https://unpkg.com/@extra-lists/is-value/
