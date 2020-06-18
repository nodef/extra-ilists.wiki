Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
lists.get(x, k);
// x: lists
// k: key
```

```javascript
const entries = require('extra-entries');

var x = [['a', 2], ['b', 4], ['c', 6], ['d', 8]];
entries.get(x, 'b');
// 4

entries.get(x, 'd');
// 8
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-entries/get
[:package:]: https://www.npmjs.com/package/@extra-entries/get
[:moon:]: https://www.npmjs.com/package/@extra-entries/get.min
[:ledger:]: https://unpkg.com/@extra-entries/get/
[get]: https://github.com/nodef/extra-entries/wiki/get
[set]: https://github.com/nodef/extra-entries/wiki/set
[remove]: https://github.com/nodef/extra-entries/wiki/remove
[:vhs:]: https://asciinema.org/a/340360
[:running:]: https://npm.runkit.com/@extra-lists/get
[:package:]: https://www.npmjs.com/package/@extra-lists/get
[:moon:]: https://www.npmjs.com/package/@extra-lists/get.min
[:ledger:]: https://unpkg.com/@extra-lists/get/
