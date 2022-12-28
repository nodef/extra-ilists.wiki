Get value at path in nested ilists.

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getPath(x, p)
// x: nested ilists
// p: path
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [2, 4, 6]];
var y = [['x', 'e', 'f'], [x, 10, 12]];
xilists.getPath(y, ['e']);
// → 10

xilists.getPath(y, ['x', 'b']);
// → 4

xilists.getPath(y, ['x', 'b', 'c']);
// → undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[get]: https://github.com/nodef/extra-ilists/wiki/get
[set]: https://github.com/nodef/extra-ilists/wiki/set
[remove]: https://github.com/nodef/extra-ilists/wiki/remove
[getAll]: https://github.com/nodef/extra-ilists/wiki/getAll
[getPath]: https://github.com/nodef/extra-ilists/wiki/getPath
[hasPath]: https://github.com/nodef/extra-ilists/wiki/hasPath
