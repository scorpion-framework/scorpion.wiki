Validation is used to validate user input given in the request's query parameters and in the request's body.

The `Validation` class stores errors (`Validation.Error`) in the `error` public property. `Validation` is used internally for validation but can also be used as a route parameter (usually after a parameter marked with `@Body`), where additional validation can be done.

The class provides a property to check whether it is valid or not called `valid`.