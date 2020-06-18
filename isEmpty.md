Checks if lists is empty. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [size], [isEmpty].

```javascript
lists.isEmpty(x);
// x: lists
```

```javascript
const lists = require('extra-lists');

var x = [[], []];
var x = [['a', 1], ['b', 2], ['c', 3]];
lists.isEmpty(x);
// false

var x = [[], []];
var x = [];
lists.isEmpty(x);
// true
```

### references

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)

[size]: https://github.com/nodef/extra-lists/wiki/size
[isEmpty]: https://github.com/nodef/extra-lists/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/340367
[:running:]: https://npm.runkit.com/@extra-lists/is-empty
[:package:]: https://www.npmjs.com/package/@extra-lists/is-empty
[:moon:]: https://www.npmjs.com/package/@extra-lists/is-empty.min
[:ledger:]: https://unpkg.com/@extra-lists/is-empty/
