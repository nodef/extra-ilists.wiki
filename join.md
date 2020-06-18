Joins values together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
lists.join(x, [sep], [asc]);
// x:   lists
// sep: separator (,)
// asc: associator (=)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
entries.join(x);
// 'a=1,b=2,c=3'

entries.join(x, ', ', ' => ');
// 'a => 1, b => 2, c => 3'
```

### references

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

[:running:]: https://npm.runkit.com/@extra-entries/join
[:package:]: https://www.npmjs.com/package/@extra-entries/join
[:moon:]: https://www.npmjs.com/package/@extra-entries/join.min
[:ledger:]: https://unpkg.com/@extra-entries/join/
[:vhs:]: https://asciinema.org/a/340374
[:running:]: https://npm.runkit.com/@extra-lists/join
[:package:]: https://www.npmjs.com/package/@extra-lists/join
[:moon:]: https://www.npmjs.com/package/@extra-lists/join.min
[:ledger:]: https://unpkg.com/@extra-lists/join/
