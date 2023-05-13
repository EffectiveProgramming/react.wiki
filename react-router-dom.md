# Overview

# Elements

## `<Router>`

- `Router / Routes / Route`
- Surround _entire_ application with `<Router>` allows you to use `<Routes><Route> ...` through the application

- Need to wrap your "pages" in some form of the `<Route>` element
- surround your elements with the `<Router>` elements
- link to any particular route with `<Route path='/about' />`
- replace `<a ...>` with `<Link ...>`

## `<Route>`
- defines a page
- is not a link to a page

## `<Navigate>`

- allows you, from within logic, to redirect to some other route
- user interaction not necessary
- can return `<Navigate ...>`
- also includes a function `const navigate = useNavigate()` that can be invoked from something like a `<Button ...>` onClick handler
