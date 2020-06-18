Checks if value is lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
lists.is(v);
// v: value
```

```javascript
const entries = require('extra-entries');

entries.is([['a', 1], ['b', 2]]);
// true

entries.is([]);
// true

entries.is(1);
// false
```

### references

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)

[:running:]: https://npm.runkit.com/@extra-entries/is
[:package:]: https://www.npmjs.com/package/@extra-entries/is
[:moon:]: https://www.npmjs.com/package/@extra-entries/is.min
[:ledger:]: https://unpkg.com/@extra-entries/is/
[:vhs:]: https://asciinema.org/a/340365
[:running:]: https://npm.runkit.com/@extra-lists/is
[:package:]: https://www.npmjs.com/package/@extra-lists/is
[:moon:]: https://www.npmjs.com/package/@extra-lists/is.min
[:ledger:]: https://unpkg.com/@extra-lists/is/
