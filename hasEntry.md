Check if ilists has an entry.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomEntry], [entries], [hasEntry].

<br>

```javascript
function hasEntry(x, e, fc, fm)
// x:  ilists
// e:  search entry
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
xilists.hasEntry(x, ['c', 3]);
// → false

xilists.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xilists.hasEntry(x, ['c', 3], null, v => Math.abs(v));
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
[randomEntry]: https://github.com/nodef/extra-ilists/wiki/randomEntry
[entries]: https://github.com/nodef/extra-ilists/wiki/entries
