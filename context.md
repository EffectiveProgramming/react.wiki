# Overview

- While not perfect, think of a `Context` as a sort of bag. It hold things we decide to store in it.
- A `Context` can also hold functionality that modifies the contents of said bag.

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