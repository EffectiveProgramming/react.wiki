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

## destructuring

- neat
- the outer `{ ... }` of the parameter denotes we are passing an _object_
- the term `user` is destructuring - it is like a named argument and can be used directly
- in this case, we can use "all" the properties on `user`

```javascript
function foo({ user }) {
   console.log("login: " + user.prop1);
   console.log("login: " + user.prop2);
}
```

- in this case, we are further destructing `user`
- in this case, we are only providing access to `login` and `age`

```javascript
function foo({ user: { login, age }}) {
   console.log("login: " + login);
   console.log("age: " + age);
}
```