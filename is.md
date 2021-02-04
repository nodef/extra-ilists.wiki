Checks if value is lists.
[:package:](https://www.npmjs.com/package/@extra-lists/is)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/is)
[:vhs:](https://asciinema.org/a/340765)
[:moon:](https://www.npmjs.com/package/@extra-lists/is.min)
[:scroll:](https://unpkg.com/@extra-lists/is/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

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
