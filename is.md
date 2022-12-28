Check if value is ilists.

<br>

```javascript
function is(v)
// v: value
```

```javascript
const xilists = require('extra-ilists');

xilists.is([['a', 'b'], [1, 2]]);
// → true

xilists.is([[], []]);
// → true

xilists.is(1);
// → false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
