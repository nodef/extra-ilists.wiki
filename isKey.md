Checks if entries has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
entries.isKey(x, k);
// x: entries
// k: key?
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3]];
entries.isKey(x, 'd');
// false

entries.isKey(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-entries/is-key
[:package:]: https://www.npmjs.com/package/@extra-entries/is-key
[:moon:]: https://www.npmjs.com/package/@extra-entries/is-key.min
[:ledger:]: https://unpkg.com/@extra-entries/is-key/
[key]: https://github.com/nodef/extra-entries/wiki/key
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[isKey]: https://github.com/nodef/extra-entries/wiki/isKey
[:vhs:]: https://asciinema.org/a/340371
