# Cheat Sheet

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

## concat

- concatting does not mutate the original array
- https://dmitripavlutin.com/javascript-merge-arrays/#:~:text=Merge%20using%20array.concat(),-If%20you%20prefer&text=concat()%20method%20doesn't,array%20having%20the%20merge%20result.
