Creates lists from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
lists.fromEntries(es);
// es: entries
```

```javascript
const lists = require('extra-lists');

var es = [['a', 1], ['b', 2], ['c', 3]];
lists.fromEntries(es).map(c => [...c]);
// [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-lists/from-entries
[:package:]: https://www.npmjs.com/package/@extra-lists/from-entries
[:moon:]: https://www.npmjs.com/package/@extra-lists/from-entries.min
[:ledger:]: https://unpkg.com/@extra-lists/from-entries/
[:vhs:]: https://asciinema.org/a/341144
