Checks if two lists are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
lists.isEqual(x, y, [fc], [fm]);
// x:  lists
// y:  another lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2]];
var y = [['a', 1], ['b', 2]];
entries.isEqual(x, y);
// true

var y = [['a', 11], ['b', 12]];
entries.isEqual(x, y);
// false

entries.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

entries.isEqual(x, y, null, v => v % 10);
// true
```

### references

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[compare]: https://github.com/nodef/extra-entries/wiki/compare
[isEqual]: https://github.com/nodef/extra-entries/wiki/isEqual
[:running:]: https://npm.runkit.com/@extra-entries/is-equal
[:package:]: https://www.npmjs.com/package/@extra-entries/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-entries/is-equal.min
[:ledger:]: https://unpkg.com/@extra-entries/is-equal/
[:vhs:]: https://asciinema.org/a/340370
[:running:]: https://npm.runkit.com/@extra-lists/is-equal
[:package:]: https://www.npmjs.com/package/@extra-lists/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-equal.min
[:ledger:]: https://unpkg.com/@extra-lists/is-equal/
