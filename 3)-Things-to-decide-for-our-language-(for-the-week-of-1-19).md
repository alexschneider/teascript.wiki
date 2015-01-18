1. We discussed briefly how we like some of the implicit type conversion that happens in JavaScript. We need to decide exactly what we want to coerce. (example of coercion seen below; undefined -> false)
```javascript
// the following script alerts "Goodbye"
var x = undefined;
if (x) {
    alert("Hello");
} else {
    alert("Goodbye");
}
```  
2. Syntax that distinguishes for loops with a counter from for loops without