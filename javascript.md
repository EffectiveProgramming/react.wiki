# Cheat Sheet

## References

## Spread Operator

- https://www.geeksforgeeks.org/javascript-spread-operator/
- useful in destructing
- in assignment, makes sure to _copy_ data (as opposed to creating a reference)

```javascript
// a and b point to the same array
const a = [1,2,3];
const b = a;

// a and b point to different arrays
const a = [1,2,3];
const b = [...a];
```