How to create a project?

* consider [vite](https://vitejs.dev/guide/why.html)

```
// create a directory
// from within the directory
$ npm create vite .
$ npm i
$ npm i zustand
# npm run dev
```

How to `map` through a list of elements?

* the _function_ brackets are actually parens (...)

```
<div>
   {Weeks.map((week) => (
      <p>{week.id}</p>
   ))}
</div>
```

How to use react-router-dom?

* Need to wrap your "pages" in some form of the `<Route>` element
* surround your elements with the `<Router>` elements
* link to any particular route with `<Route path='/about' />`
* replace `<a ...>` with `<Link ...>`
