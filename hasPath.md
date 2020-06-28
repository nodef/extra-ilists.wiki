Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
lists.get(x, k);
// x: lists
// k: key
```

```javascript
const lists = require('extra-lists');

var x = [['a', 'b', 'c'], [2, 4, 6]];
var y = [['x', 'e', 'f'], [x, 10, 12]];
lists.hasPath(y, ['e']);
// true

lists.hasPath(y, ['x', 'b']);
// true

lists.hasPath(y, ['x', 'b', 'c']);
// false
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

