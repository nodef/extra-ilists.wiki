Checks if entries has an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [entry], [isEntry].

```javascript
entries.isEntry(x, e, [fc], [fm]);
// x:  entries
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3]];
entries.isEntry(x, ['c', 3]);
// false

entries.isEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.isEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-entries/is-entry
[:package:]: https://www.npmjs.com/package/@extra-entries/is-entry
[:moon:]: https://www.npmjs.com/package/@extra-entries/is-entry.min
[:ledger:]: https://unpkg.com/@extra-entries/is-entry/
[entry]: https://github.com/nodef/extra-entries/wiki/entry
[isEntry]: https://github.com/nodef/extra-entries/wiki/isEntry
[:vhs:]: https://asciinema.org/a/340369
