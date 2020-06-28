Checks if map has an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [entry], [entries], [hasEntry].

```javascript
lists.isEntry(x, e, [fc], [fm]);
// x:  a map
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
lists.hasEntry(x, ['c', 3]);
// false

lists.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

lists.hasEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

