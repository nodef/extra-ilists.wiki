Check if nested ilists has a path.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
function hasPath(x, p)
// x: nested ilists
// p: search path
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [2, 4, 6]];
var y = [['x', 'e', 'f'], [x, 10, 12]];
xilists.hasPath(y, ['e']);
// → true

xilists.hasPath(y, ['x', 'b']);
// → true

xilists.hasPath(y, ['x', 'b', 'c']);
// → false
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[has]: https://github.com/nodef/extra-ilists/wiki/has
[hasValue]: https://github.com/nodef/extra-ilists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ilists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ilists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-ilists/wiki/hasPath
[getPath]: https://github.com/nodef/extra-ilists/wiki/getPath
