Removes first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [shift], [shift$].

```javascript
lists.shift(x);
// x: lists
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3]];
[...entries.shift(x)];
// [ [ 'b', 2 ], [ 'c', 3 ] ]

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
[...entries.shift(x)];
// [ [ 'b', 2 ], [ 'c', 3 ], [ 'd', 4 ] ]
```

### references

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-entries/shift
[:package:]: https://www.npmjs.com/package/@extra-entries/shift
[:moon:]: https://www.npmjs.com/package/@extra-entries/shift.min
[:ledger:]: https://unpkg.com/@extra-entries/shift/
[shift]: https://github.com/nodef/extra-entries/wiki/shift
[shift$]: https://github.com/nodef/extra-entries/wiki/shift$
[:vhs:]: https://asciinema.org/a/340395
[:running:]: https://npm.runkit.com/@extra-lists/shift
[:package:]: https://www.npmjs.com/package/@extra-lists/shift
[:moon:]: https://www.npmjs.com/package/@extra-lists/shift.min
[:ledger:]: https://unpkg.com/@extra-lists/shift/
