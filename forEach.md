Calls a function for each value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
lists.forEach(x, fc);
// x:  lists
// fc: called function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3], ['d', -4]];
entries.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

### references

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach: sugarjs](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach: @manuelstofer](https://www.npmjs.com/package/foreach)

[:running:]: https://npm.runkit.com/@extra-entries/for-each
[:package:]: https://www.npmjs.com/package/@extra-entries/for-each
[:moon:]: https://www.npmjs.com/package/@extra-entries/for-each.min
[:ledger:]: https://unpkg.com/@extra-entries/for-each/
[:vhs:]: https://asciinema.org/a/340358
[:running:]: https://npm.runkit.com/@extra-lists/for-each
[:package:]: https://www.npmjs.com/package/@extra-lists/for-each
[:moon:]: https://www.npmjs.com/package/@extra-lists/for-each.min
[:ledger:]: https://unpkg.com/@extra-lists/for-each/
