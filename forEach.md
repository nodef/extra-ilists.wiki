Calls a function for each value.
[:package:](https://www.npmjs.com/package/@extra-lists/for-each)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/for-each)
[:vhs:](https://asciinema.org/a/340760)
[:moon:](https://www.npmjs.com/package/@extra-lists/for-each.min)
[:scroll:](https://unpkg.com/@extra-lists/for-each/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

<br>

```javascript
lists.forEach(x, fc);
// x:  lists
// fc: called function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
lists.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

<br>
<br>


## References

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach: sugarjs](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach: @manuelstofer](https://www.npmjs.com/package/foreach)
