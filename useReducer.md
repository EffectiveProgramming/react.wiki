# Overview

- like a fancy `useState`
- mimics redux
- https://www.robinwieruch.de/javascript-reducer/

```javascript
const SomeInitialState = {
   numberOfTries: 4,
   randomValueToGuess: 83
}

const [state, dispatch] = useReducer(SomeContext, SomeInitialState)

// ...

dispatch({ action: 'GUESS', payload: 8 })

// ...

function SomeReducer({ state, action }) {
   switch (action.type) {
      case 'GUESS':
         return {
            ...state,
            numberOfTries: state.numberOfTries + 1,
         }
      default:
         return state
   }
}


```