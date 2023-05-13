# Overview

- a route is sorta like a page

# Elements

## Router

- `Router / Routes / Route`
- Surround _entire_ application with `<Router>` allows you to use `<Routes><Route> ...` through the application
- Need to wrap your "pages" in some form of the `<Route>` element

## Routes

- all `<Route>` elements must live within a `<Routes>` element

## Route

- defines a page
- is not a link to a page
- inlines any particular _page_ with `<Route path='/about' />`

## Link

- prefer `<Link ...>` to `<a ...>`

## Navigate

- allows you, from within logic, to redirect to some other route
- user interaction not necessary
- can return `<Navigate ...>`
- also includes a function `const navigate = useNavigate()` that can be invoked from something like a `<Button ...>` onClick handler
