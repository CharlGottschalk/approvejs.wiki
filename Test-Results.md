All tests return a default object as a result, always containing at least two properties.

```javascript
{
   approved: true|false,
   errors: []
}
```

`result.approved` will be `true` if the test passed and `false` if the test failed.

`result.errors` is an array containing any error messages if the test failed.

Some tests, such as the [strength](Buit-In-Tests#strength) test, might return additional properties with the default result. Learn more from [built in tests](Buit-In-Tests).

### Accessing Errors

You can access errors returned by the result in one of two ways:

##### Errors Property

```javascript
for (var i = result.errors.length - 1; i >= 0; i--) {
   console.log(result.errors[i]);
}
```

##### .each Method

The result object exposes an `each()` method for easily getting to errors.

```javascript
result.each(function(error) {
   console.log(error);
});
```

### Error Formatting

_Error messages are already formatted, so you can just display them however you wish._