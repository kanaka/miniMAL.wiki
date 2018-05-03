# miniMAL FAQ

## What is the goal of miniMAL?

The goal of miniMAL is to be a Lisp implementation that is as small as possible without sacrificing powerful features like macros, closures, TCO and host language interop.

## What is Lisp-0?

*Lisp-2* languages (e.g. Common Lisp) is one in which data variable names and function names live in separate namespaces. In *Lisp-1* languages (e.g. Scheme and Clojure), data variable names and function names live in the same namespace. The term *Lisp-0* was invented to describe languages (e.g. miniMAL) where strings live in the same namespace as functions and data variables. In other words a string such as `"foo"` is actually evaluated as a symbol. To prevent evaluation of strings as symbols, the string must be quoted: ```['`', "foo"]```.

Forgetting to quote strings is a common mistake when writing miniMAL programs. For example, the following program will result in an error (unless toString happens to be defined in the environment):

```js
[".", 123, "toString"]
```

To call the toString() method of the number, the method name must be quoted to prevent symbol evaluation:

```js
[".", 123, ["`", "toString"]]
```