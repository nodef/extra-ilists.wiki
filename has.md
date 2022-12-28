Check if ilists has a key.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomKey], [keys], [has].

<br>

```javascript
function has(x, k)
// x: ilists
// k: search key
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
xilists.has(x, 'd');
// → false

xilists.has(x, 'c');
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
[randomKey]: https://github.com/nodef/extra-ilists/wiki/randomKey
[keys]: https://github.com/nodef/extra-ilists/wiki/keys
