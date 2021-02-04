Picks an arbitrary value.
[:package:](https://www.npmjs.com/package/@extra-lists/value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/value)
[:vhs:](https://asciinema.org/a/340808)
[:moon:](https://www.npmjs.com/package/@extra-lists/value.min)
[:scroll:](https://unpkg.com/@extra-lists/value/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [value], [values], [isValue].

<br>

```javascript
lists.value(x, [r]);
// x: lists
// r: random seed 0->1
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.value(x);
// 3

lists.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[value]: https://github.com/nodef/extra-lists/wiki/value
[values]: https://github.com/nodef/extra-lists/wiki/values
[isValue]: https://github.com/nodef/extra-lists/wiki/isValue
