Check if ilists has a value.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  ilists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
xilists.hasValue(x, 3);
// → false

xilists.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

xilists.hasValue(x, 3, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[has]: https://github.com/nodef/extra-ilists/wiki/has
[hasValue]: https://github.com/nodef/extra-ilists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ilists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ilists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-ilists/wiki/hasPath
[randomValue]: https://github.com/nodef/extra-ilists/wiki/randomValue
[values]: https://github.com/nodef/extra-ilists/wiki/values
