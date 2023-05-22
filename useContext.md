# Overview

- While not perfect, think of a `Context` as a sort of bag. It hold things we decide to store in it.
- A `Context` can also hold functionality that modifies the contents of said bag.
- In some wildly high level sort of way, `useContext` provides a way to _pull_ properties. To a certain extent, this reminds me of inverse dependency injection but the old style. We don't _push_ dependent data into the component. Instead, we require the Component to _pull_ the data from a central store somewhere. A sort of catalog lookup. Reminds me of the popular [service locator](http://www.corej2eepatterns.com/ServiceLocator.htm) pattern formalized in J2EE before Spring convinced us all to pass props down and into classes instead of making them responsible for doing something opaque internally to "get" these props.
- The interesting part here is that in any case, the class needs to know what it needs. It isn't dynamically going to be able to handle a _new_ property. It _knows_ what it needs. It _knows_ to look for properties. In my mind, it isn't that much of a stretch to ask the component to _pull_ these props. Although, this is a form of data hiding - especially when it comes to writing tests. You can't instantiate something without passing in the require props ... so testing dependencies and mock objects is more obvious when you've got to literally pass them in as part of instantiation. Testing by _remembering_ which props to set in the context is inherently more error-prone.

## Usage

- On some level of the DOM, we insert a `Context` (conventionally knowns as a `Provider`) that exposes values of the `Context`
- Generational children of the inserted `Context` can access the values of said `Context` via `useContext`

## Tricky

How can I "refilter" and item list that has changed in the context?

- `useContext` to get ahold of **items**
- `useEffect` to _filter_ the items from `useContext` to a stateful list
- `useState` to save the resulting filtered list
- when the items in `useContext` change, then `useEffect` will fire and update the items represented in `useState` which will cause the component to redraw
- question ... will the component redraw 2 times then? once when the items in `useContext` change then again, as a side effect of `useEffect` when when the items in `useState` change?
- where can I put a `console.log(..)` statement that fires every time a component is updated/redraws?

```javascript
function Component() {
   const { items } = useContext(ItemProvider);
   const [filteredItems, setFilteredItems] = useState([]);
   useEffect(() => {
      const latestFilteredItems = items.filter((item) => { ... }
      setFilteredItems(latestFilteredItems);
   }, [items]);
}
```

# Functions

## createContext

## useContext

* hook