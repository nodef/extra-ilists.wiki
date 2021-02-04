Gets values at keys.
[:package:](https://www.npmjs.com/package/@extra-lists/get-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-lists)
[:running:](https://npm.runkit.com/@extra-lists/get-all)
[:vhs:](https://asciinema.org/a/340762)
[:moon:](https://www.npmjs.com/package/@extra-lists/get-all.min)
[:scroll:](https://unpkg.com/@extra-lists/get-all/)
[:newspaper:](https://nodef.github.io/extra-lists/)
[:blue_book:](https://github.com/nodef/extra-lists/wiki/)

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
lists.getAll(x, ks);
// x:  lists
// ks: keys
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
lists.getAll(x, ['b', 'd']);
// [ 4, 8 ]

lists.getAll(x, ['e']);
// [ undefined ]
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
[remove]: https://github.com/nodef/extra-lists/wiki/remove
[getAll]: https://github.com/nodef/extra-lists/wiki/getAll
[getPath]: https://github.com/nodef/extra-lists/wiki/getPath
