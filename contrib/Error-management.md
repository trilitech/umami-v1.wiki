### Extensible variants

An extensible variant type is a type initiated by an empty definition `..` and extended later in the code (at the type-checking level, so statically, not at execution time).

For example here, I have two files

`Error.re`
```
type t = ..;
```

`A.re`
```
type Error.t += AError;
```

I extended the `Error.t` type in another place than its definition. I could now use this type and its extension in another file.
`B.re`
```
let handle = e =>
  switch(e) {
  | AError => Js.log("AError")
  | _ => Js.log("Unhandled error")
  }
```

A specificity of extensible types is that a pattern match must handle the `_` to be considered as exhaustive.

### Usage in Umami

Using extensible variants, we completely flatten errors and continue to use the `Future.t(Result.t(_))` monad everywhere. 

The module `Errors` stores 

- an extensible type `t` being the global error type.
- a toplevel reference `handlers` that other files will fill up with all errors handlers 
- a `registerHandlers` function that updates the handlers reference to encapsulate the implementation

```
type t = ..;

let handlers = ref([]);

let registerHandler = (f) => {
  handlers := [(f), ...handlers.contents];
};
```

Then, when a develop wants to add an error, they must do the following

```
type Errors.t +=
  | Generic(string);

let () =
  registerHandler(
    "Generic",
    fun
    | Generic(s) => printGeneric(s)->Some
    | _ => None,
  );

```
**BEWARE** : if an error is added in `Errors.t` but no handler is registered, it will fail to find a printer during execution and show something generic that could be harder to debug.

### Scope and origin

- The `scope` of an error is a string name given to a registered handler. It allows to add information for debugging in the logs page to show from where the error arrose. 
- The `origin` of a log is defined at a higher level where the log is shown

With the both information, we have the top of the call stack (the `origin`) and the bottom (the `scope`).

For example, an error when fetching wallet files for aliases would give `Alias/System`. An error in an operation would give `Taquito/Operation`.