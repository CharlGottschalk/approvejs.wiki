ApproveJs ships with various tests built in to get you started right away.

All tests return an object as a result, always containing at least two properties.

```javascript
{
   approved: true|false,
   errors: []
}
```

`result.approved` will be `true` if the test passed and `false` if the test failed.

`result.errors` is an array containing any error messages if the test failed. These error messages are already formatted, so you can just display them however you wish.


### The following rules are included in ApproveJs:

#### ***required***:

   Checks if the value is not empty or null or undefined
   
   
   
   ```javascript
   var result = approve.value('value', {required: true});
   ```

#### ***email***:

   Checks if the value is a valid email address

#### ***url***:

   Check if the value is a valid web address

#### ***cc***:

   Checks if the value is a valid credit card number

#### ***alphaNumeric***:

   Checks if the value contains both letters and numbers

#### ***numeric***:

   Checks if the value is a number

#### ***alpha***:

   Checks if the value contains only letters

#### ***decimal***:

   Checks if the value is a valid decimal

#### ***currency***:

   Checks if the value is a valid currency value

#### ***ip***:

   Checks if the value is a valid ipv4 or ipv6 address

#### ***min***:

   Checks if the value has a minimum of _n_ characters

#### ***max***:

   Checks if the value has a maximum of _n_ characters

#### ***range***:

   Checks if the value's character length is between a minimum and maximum

#### ***equal***:

   Checks if the value equals the value of another field

#### ***format***:

   Checks if the value passes a custom regular expression

#### ***strength***:

   Checks if the value is a strong password

