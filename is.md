Checks if value is lists. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
lists.is(v);
// v: value
```

```javascript
const lists = require('extra-lists');

lists.is([['a', 'b'], [1, 2]]);
// true

lists.is([[], []]);
// true

lists.is(1);
// false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)

[:running:]: https://npm.runkit.com/@extra-lists/is
[:package:]: https://www.npmjs.com/package/@extra-lists/is
[:moon:]: https://www.npmjs.com/package/@extra-lists/is.min
[:ledger:]: https://unpkg.com/@extra-lists/is/
[:vhs:]: https://asciinema.org/a/340765
