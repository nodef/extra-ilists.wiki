Picks an arbitrary key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
entries.key(x, [r]);
// x: entries
// r: random seed 0->1
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
entries.key(x);
// 'c'

entries.key(x, 0.5);
// 'b'
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-entries/key
[:package:]: https://www.npmjs.com/package/@extra-entries/key
[:moon:]: https://www.npmjs.com/package/@extra-entries/key.min
[:ledger:]: https://unpkg.com/@extra-entries/key/
[key]: https://github.com/nodef/extra-entries/wiki/key
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[isKey]: https://github.com/nodef/extra-entries/wiki/isKey
[:vhs:]: https://asciinema.org/a/340375
