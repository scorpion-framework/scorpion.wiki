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

    @HigherThan100("The number must be higher than 100")
    long number;

}
```

#### Provided validators

Some common validators are provided to simplify the process:
- `NotEmpty` checks that strings are not empty.
- `Min` checks that strings' length is higher or equals the given number.
- `Max` checks that strings' length is lower or equals to the given number.
- `NotZero` checks that numbers are different from 0.
- `Regex` compares the input string to the given regular expression and only validates it when it perfectly matches.
- `Email` validates an email address using `std.uri.emailLength`.

`Optional` is a special attribute that indicates that the field is valid when it's not present in the request or it's empty.
