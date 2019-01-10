Validation is used to validate user input given in the request's query parameters and in the request's body.

The `Validation` class stores errors (`Validation.Error`), that contain the field where the error has happened and the error message, in the `error` public property. `Validation` is used internally for validation but can also be used as a route parameter (usually after a parameter marked with `@Body`), where additional validation can be done.

The class provides a property to check whether it is valid or not called `valid`.

### Validation of the request's body

The request's body can be converted to a `struct` or a `class` and attributes can be added to their members to perform custom validation actions.

A custom validator is an alias of `CustomValidation`, which contains a validation function and a message, used to construct the `Validation.Error` in case the validation fails.

For example, a validator that checks whether a number is higher than 100 will look like this:
```d
bool higherThan100(long number) {
    return number > 100;
}

alias HigherThan100 = CustomValidation!higherThan100;
```

and it can be added to the validation by adding it as attribute:
```d
struct Number {

    @HigherThan100
    long number;

}
```
