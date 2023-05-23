# How to `map` through a list of elements?

* when returning a DOM, the surrounding brackets are actually parens (...)

```jsx
<div>
   {Weeks.map((week) => (
      <p>{week.id}</p>
   ))}
</div>
```

