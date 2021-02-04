Checks if lists is empty.
[:package:](https://www.npmjs.com/package/@extra-lists/is-empty)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/is-empty)
[:vhs:](https://asciinema.org/a/340768)
[:moon:](https://www.npmjs.com/package/@extra-lists/is-empty.min)
[:scroll:](https://unpkg.com/@extra-lists/is-empty/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [size], [isEmpty].

<br>

```javascript
lists.isEmpty(x);
// x: lists
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.isEmpty(x);
// false

var x = [[], []];
lists.isEmpty(x);
// true
```

<br>
<br>


## References

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)

[size]: https://github.com/nodef/extra-lists/wiki/size
[isEmpty]: https://github.com/nodef/extra-lists/wiki/isEmpty
