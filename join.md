Joins values together.
[:package:](https://www.npmjs.com/package/@extra-lists/join)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/join)
[:vhs:](https://asciinema.org/a/340775)
[:moon:](https://www.npmjs.com/package/@extra-lists/join.min)
[:scroll:](https://unpkg.com/@extra-lists/join/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.join(x, [sep], [asc]);
// x:   lists
// sep: separator (,)
// asc: associator (=)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
lists.join(x);
// 'a=1,b=2,c=3'

lists.join(x, ', ', ' => ');
// 'a => 1, b => 2, c => 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
