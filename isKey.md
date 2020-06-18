Checks if lists has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [isKey].

```javascript
lists.isKey(x, k);
// x: lists
// k: key?
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', -3]];
lists.isKey(x, 'd');
// false

lists.isKey(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[key]: https://github.com/nodef/extra-lists/wiki/key
[keys]: https://github.com/nodef/extra-lists/wiki/keys
[isKey]: https://github.com/nodef/extra-lists/wiki/isKey
[:vhs:]: https://asciinema.org/a/340371
[:running:]: https://npm.runkit.com/@extra-lists/is-key
[:package:]: https://www.npmjs.com/package/@extra-lists/is-key
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-key.min
[:ledger:]: https://unpkg.com/@extra-lists/is-key/
