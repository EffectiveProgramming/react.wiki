# Overview

- https://blog.maisie.ink/react-ref-autofocus/
- `autofocus` != `autoFocus`

## autofocus

- html directive
- does not consistently work when elements are _added_ to the DOM

## autoFocus

- react element
- works well when elements are conditionally added to the DOM
- does _not_ rely on the html `autofocus` property

## focus

- if you can time it correctly, you can _manually_ invoked `focus()` on the element

## refs

- you can set these and then manually refer to them in react code at the appropriate times
