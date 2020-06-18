Checks if map has an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [entry], [isEntry].

```javascript
lists.isEntry(x, e, [fc], [fm]);
// x:  a map
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', -3]];
lists.isEntry(x, ['c', 3]);
// false

lists.isEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.isEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[entry]: https://github.com/nodef/extra-lists/wiki/entry
[isEntry]: https://github.com/nodef/extra-lists/wiki/isEntry
[:vhs:]: https://asciinema.org/a/340369
[:running:]: https://npm.runkit.com/@extra-lists/is-entry
[:package:]: https://www.npmjs.com/package/@extra-lists/is-entry
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-entry.min
[:ledger:]: https://unpkg.com/@extra-lists/is-entry/
