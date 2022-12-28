List all key-value pairs.

> Similar: [keys], [values], [entries].

<br>

```javascript
function entries(x)
// x: ilists
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...xilists.entries(x)];
// → [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[keys]: https://github.com/nodef/extra-ilists/wiki/keys
[values]: https://github.com/nodef/extra-ilists/wiki/values
[entries]: https://github.com/nodef/extra-ilists/wiki/entries
