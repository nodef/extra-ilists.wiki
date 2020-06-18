Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
lists.get(x, k);
// x: lists
// k: key
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 2], ['b', 4], ['c', 6], ['d', 8]];
lists.get(x, 'b');
// 4

lists.get(x, 'd');
// 8
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
[remove]: https://github.com/nodef/extra-lists/wiki/remove
[:vhs:]: https://asciinema.org/a/340360
[:running:]: https://npm.runkit.com/@extra-lists/get
[:package:]: https://www.npmjs.com/package/@extra-lists/get
[:moon:]: https://www.npmjs.com/package/@extra-lists/get.min
[:ledger:]: https://unpkg.com/@extra-lists/get/
