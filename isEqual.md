Checks if two lists are equal.
[:package:](https://www.npmjs.com/package/@extra-lists/is-equal)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/is-equal)
[:vhs:](https://asciinema.org/a/340771)
[:moon:](https://www.npmjs.com/package/@extra-lists/is-equal.min)
[:scroll:](https://unpkg.com/@extra-lists/is-equal/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [compare], [isEqual].

<br>

```javascript
lists.isEqual(x, y, [fc], [fm]);
// x:  lists
// y:  another lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
var y = [['a', 'b'], [1, 2]];
lists.isEqual(x, y);
// true

var y = [['a', 'b'], [11, 12]];
lists.isEqual(x, y);
// false

lists.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

lists.isEqual(x, y, null, v => v % 10);
// true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[compare]: https://github.com/nodef/extra-lists/wiki/compare
[isEqual]: https://github.com/nodef/extra-lists/wiki/isEqual
