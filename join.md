Join ilists together into a string.

<br>

```javascript
function join(x, sep, asc)
// x:   ilists
// sep: separator [,]
// asc: associator [=]
```

```javascript
const xilists = require('extra-ilists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xilists.join(x);
// → 'a=1,b=2,c=3'

xilists.join(x, ', ', ' => ');
// → 'a => 1, b => 2, c => 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
