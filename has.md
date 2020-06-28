Checks if lists has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

```javascript
lists.isKey(x, k);
// x: lists
// k: key?
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
lists.has(x, 'd');
// false

lists.has(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

