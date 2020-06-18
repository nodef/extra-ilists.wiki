Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
lists.value(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
entries.value(x);
// 3

entries.value(x, 0.5);
// 2
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-entries/value
[:package:]: https://www.npmjs.com/package/@extra-entries/value
[:moon:]: https://www.npmjs.com/package/@extra-entries/value.min
[:ledger:]: https://unpkg.com/@extra-entries/value/
[value]: https://github.com/nodef/extra-entries/wiki/value
[values]: https://github.com/nodef/extra-entries/wiki/values
[isValue]: https://github.com/nodef/extra-entries/wiki/isValue
[:vhs:]: https://asciinema.org/a/340406
[:running:]: https://npm.runkit.com/@extra-lists/value
[:package:]: https://www.npmjs.com/package/@extra-lists/value
[:moon:]: https://www.npmjs.com/package/@extra-lists/value.min
[:ledger:]: https://unpkg.com/@extra-lists/value/
