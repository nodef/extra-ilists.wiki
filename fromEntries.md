Convert ilists to entries.

<br>

```javascript
function fromEntries(x)
// x: entries
```

```javascript
const xilists = require('extra-ilists');

var es = [['a', 1], ['b', 2], ['c', 3]];
xilists.fromEntries(es).map(c => [...c]);
// → [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
