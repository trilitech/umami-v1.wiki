## Context

A good practice is to never put raw strings in code.
- Reusability and maintainability: Same features could use the same wording. It's easier if they share the same code in case of updating the wording
- In case of internationalization, the code should switch from one language to another, it should be as easy as switching objects. The file should be readable by non-coder.

## Implementation

An I18n system should provide a few features:

- Type constraint to ensure each language contains the same values
- String builder with typed parameter (so the field is in fact a function to call)

OCaml objects are a good way to implement such features with ReScript.
For instance,

```
let errors = {
  pub _this = this;
  pub no_secret_found = "No secrets found";
  pub secret_not_found = i => p("Secret at index %d not found!", i);
}
```

Object have typed fields as records, but doesn't require to describe the type before using it. It is less verbose than records. It is also easy to use two object value and expect a type error if they are not the same.
`p` is a short for the OCaml stdlib function `Format.sprintf`.


