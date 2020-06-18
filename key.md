Picks an arbitrary key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
lists.key(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3]];
lists.key(x);
// 'c'

lists.key(x, 0.5);
// 'b'
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[key]: https://github.com/nodef/extra-lists/wiki/key
[keys]: https://github.com/nodef/extra-lists/wiki/keys
[isKey]: https://github.com/nodef/extra-lists/wiki/isKey
[:vhs:]: https://asciinema.org/a/340375
[:running:]: https://npm.runkit.com/@extra-lists/key
[:package:]: https://www.npmjs.com/package/@extra-lists/key
[:moon:]: https://www.npmjs.com/package/@extra-lists/key.min
[:ledger:]: https://unpkg.com/@extra-lists/key/
