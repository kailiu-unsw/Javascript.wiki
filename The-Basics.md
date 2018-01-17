To learn the performance in browser of Javascript.
Course: Developing for Performance: HTTP/2
## How to write JavaScript: A crash course
### Use camelCase
``` javascript
// Variables start with lowercase letter:
var greenDuck;

// Objects and classes start with uppercase letter:
var date = Date();

// Constants are all-caps:
const = CONSTANTLYUPPERCASE;
```

### Whitespace Matters (to Humans)
``` javascript
// With whitespace (human readable):
var date = new Date();
document.body.innerHTML = "<h1>" + date + "</h1>";

// Without whitespace (machine readable):
var date=new
Date();document.body.innerHTM="<h1>"+date+"</h1>";

```
### End Each Statement with a Semicolon

### Use Comments Liberally