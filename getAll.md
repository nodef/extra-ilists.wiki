Gets values at keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
lists.getAll(x, ks);
// x:  lists
// ks: keys
```

```javascript
const entries = require('extra-entries');

var x = [['a', 2], ['b', 4], ['c', 6], ['d', 8]];
entries.getAll(x, ['b', 'd']);
// [ 4, 8 ]

entries.getAll(x, ['e']);
// [ undefined ]
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-entries/get-all
[:package:]: https://www.npmjs.com/package/@extra-entries/get-all
[:moon:]: https://www.npmjs.com/package/@extra-entries/get-all.min
[:ledger:]: https://unpkg.com/@extra-entries/get-all/
[get]: https://github.com/nodef/extra-entries/wiki/get
[set]: https://github.com/nodef/extra-entries/wiki/set
[remove]: https://github.com/nodef/extra-entries/wiki/remove
[:vhs:]: https://asciinema.org/a/340361
[:running:]: https://npm.runkit.com/@extra-lists/get-all
[:package:]: https://www.npmjs.com/package/@extra-lists/get-all
[:moon:]: https://www.npmjs.com/package/@extra-lists/get-all.min
[:ledger:]: https://unpkg.com/@extra-lists/get-all/
