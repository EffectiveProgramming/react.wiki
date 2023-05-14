# Overview

- While not perfect, think of a `Context` as a sort of bag. It hold things we decide to store in it.
- A `Context` can also hold functionality that modifies the contents of said bag.

## Usage

- On some level of the DOM, we insert a `Context` (conventionally knowns as a `Provider`) that exposes values of the `Context`
- Generational children of the inserted `Context` can access the values of said `Context` via `useContext`

# Functions

## createContext

## useContext

* hook