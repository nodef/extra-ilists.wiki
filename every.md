Checks if all values satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-lists/every)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/every)
[:vhs:](https://asciinema.org/a/340753)
[:moon:](https://www.npmjs.com/package/@extra-lists/every.min)
[:scroll:](https://unpkg.com/@extra-lists/every/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Similar: [some], [every].

<br>

```javascript
lists.every(x, ft);
// x:  lists
// ft: test function (v, k ,x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.every(x, v => v > 0);
// false

lists.every(x, v => v > -10);
// true
```

<br>
<br>


## References

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[some]: https://github.com/nodef/extra-lists/wiki/some
[every]: https://github.com/nodef/extra-lists/wiki/every
