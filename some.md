Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
lists.some(x, [ft]);
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3], ['d', -4]];
entries.some(x, v => v > 10);
// false

entries.some(x, v => v < 0);
// true
```

### references

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[:running:]: https://npm.runkit.com/@extra-entries/some
[:package:]: https://www.npmjs.com/package/@extra-entries/some
[:moon:]: https://www.npmjs.com/package/@extra-entries/some.min
[:ledger:]: https://unpkg.com/@extra-entries/some/
[some]: https://github.com/nodef/extra-entries/wiki/some
[every]: https://github.com/nodef/extra-entries/wiki/every
[:vhs:]: https://asciinema.org/a/340397
[:running:]: https://npm.runkit.com/@extra-lists/some
[:package:]: https://www.npmjs.com/package/@extra-lists/some
[:moon:]: https://www.npmjs.com/package/@extra-lists/some.min
[:ledger:]: https://unpkg.com/@extra-lists/some/
