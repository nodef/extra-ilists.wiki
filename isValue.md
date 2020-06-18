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
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3]];
entries.isValue(x, 3);
// false

entries.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.isValue(x, 3, null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-entries/is-value
[:package:]: https://www.npmjs.com/package/@extra-entries/is-value
[:moon:]: https://www.npmjs.com/package/@extra-entries/is-value.min
[:ledger:]: https://unpkg.com/@extra-entries/is-value/
[value]: https://github.com/nodef/extra-entries/wiki/value
[values]: https://github.com/nodef/extra-entries/wiki/values
[isValue]: https://github.com/nodef/extra-entries/wiki/isValue
[:vhs:]: https://asciinema.org/a/340373
[:running:]: https://npm.runkit.com/@extra-lists/is-value
[:package:]: https://www.npmjs.com/package/@extra-lists/is-value
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-value.min
[:ledger:]: https://unpkg.com/@extra-lists/is-value/
