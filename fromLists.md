Creates entries from lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromLists].

```javascript
entries.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const entries = require('extra-entries');

var ls = [['a', 'b', 'c'], [1, 2, 3]];
[...entries.fromLists(ls)];
// [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-entries/from-lists
[:package:]: https://www.npmjs.com/package/@extra-entries/from-lists
[:moon:]: https://www.npmjs.com/package/@extra-entries/from-lists.min
[:ledger:]: https://unpkg.com/@extra-entries/from-lists/
[from]: https://github.com/nodef/extra-entries/wiki/from
[fromLists]: https://github.com/nodef/extra-entries/wiki/fromLists
[:vhs:]: https://asciinema.org/a/340359
