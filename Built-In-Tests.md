ApproveJs ships with various tests built in to get you started right away.

All tests return a default object as a [result](Test-Results).


### The following tests are included in ApproveJs:
---

#### **required**


Checks if the value is not empty or null or undefined.

**Parameters:** *none*  

**Result:** *default*

**Message:** `'{title} is required'`

###### Example:

```javascript
var rule = {
    required: true
};
var result = approve.value('value', rule);
```

---

#### **email**

Checks if the value is a valid email address.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid email address'`

###### Example:

```javascript
var rule = {
    email: true
};
var result = approve.value('user@domain.com', rule);
```

---

#### **url**

Check if the value is a valid web address.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid web address'`

###### Example:

```javascript
var rule = {
    url: true
};
var result = approve.value('http://www.domain.com', rule);
```

---

#### **cc**

Checks if the value is a valid credit card number.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid credit card number'`

###### Example:

```javascript
var rule = {
    cc: true
};
var result = approve.value('000000000000000', rule);
```

---

#### **alphaNumeric**

Checks if the value contains both letters and numbers.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} may only contain [A-Za-z] and [0-9]'`

###### Example:

```javascript
var rule = {
    alphaNumeric: true
};
var result = approve.value('Some Text 123', rule);
```

---

#### **numeric**

Checks if the value is a number.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} may only contain [0-9]'`

###### Example:

```javascript
var rule = {
    numeric: true
};
var result = approve.value(123, rule);
```

---

#### **alpha**

Checks if the value contains only letters.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} may only contain [A-Za-z]'`

##### Example:

```javascript
var rule = {
    alpha: true
};
var result = approve.value('Some Text', rule);
```

---

#### **decimal**

Checks if the value is a valid decimal.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid decimal'`

###### Example:

```javascript
var rule = {
    decimal: true
};
var result = approve.value(10.50, rule);
```

---

#### **currency**

Checks if the value is a valid currency value.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid currency value'`

###### Example:

```javascript
var rule = {
    currency: true
};
var result = approve.value(9.99, rule);
```

---

#### **ip**

Checks if the value is a valid ipv4 or ipv6 address.

**Parameters:** *none*

**Result:** *default*

**Message:** `'{title} must be a valid IP address'`

###### Example:

```javascript
var rule = {
    ip: true
};
var result = approve.value('192.16.118.25', rule);
```

---

#### **min**

Checks if the value has a minimum of _n_ characters.

**Parameters:**

- `min`: minimum length

**Result:** *default*

**Message:** `'{title} must be a minimum of {min} characters'`

###### Example:

```javascript
var rule = {
    min: 5
};
var result = approve.value('Some Text', rule);
```

---

#### **max**

Checks if the value has a maximum of _n_ characters.

**Parameters:**

- `max`: maximum length 

**Result:** *default*

**Message:** `'{title} must be a maximum of {max} characters'`

###### Example:

```javascript
var rule = {
    max: 20
};
var result = approve.value('Some Text', rule);
```

---

#### **range**

Checks if the value's character length is between a minimum and maximum.

**Parameters:** 

- `min`: minimum length
- `max`: maximum length

**Result:** *default*

**Message:** `'{title} must be a minimum of {min} and a maximum of {max} characters'`

###### Example:

```javascript
var rule = {
    range: {
        min: 5,
        max: 20
    }
};
var result = approve.value('Some Text', rule);
```

---

#### **equal**

Checks if the value equals another value.

**Parameters:** 

- `value`: The other value to compare with.
- `field`: The name of the other value for correctly formatting errors.

**Result:** *default*

**Message:** `'{field} must be equal to {title}'`

###### Example:

```javascript
var rule = {
    title: 'Password'
    equal: {
        value: 'Other text',
        field: 'Confirm Password'
    }
};
var result = approve.value('Some Text', rule);
```

---

#### **format**

Checks if the value passes a custom regular expression.

**Parameters:** 

- `regex`: a regular expression to test against

**Result:** *default*

**Message:** `'{title} did not pass the [{regex}] test'`

###### Example:

```javascript
var rule = {
    format: /^[A-Za-z]+$/
};
var result = approve.value('Some Text', rule);
```

---

#### **strength**

Checks if the value is a strong password like string.

It checks based on a 6 point score:

- value >= minimum required length ? +1 point
- value contains at least one lowercase character ? +1 point\*
- value contains at least one uppercase character ? +1 point\*
- value contains at least one numeric character ? +1 point\*
- value contains at least one special character ? +1 point\*
- value >= minimum bonus length ? +1 point\*

\*Point is only awarded if value >= minimum length.


**Parameters:**

- `min`: The minimum length a password must be. Default `8`.
- `bonus`: The minimum length a password must be, higher than `min` for a bonus point. Default `10`.

**Options:**

- `messages`: The default error messages for the password score.
   * `isMinimum`: `'{title} must be at least {min} characters'`
   * `hasLower`: `'{title} must have at least 1 lower case character'`
   * `hasUpper`: `'{title} must have at least 1 upper case character'`
   * `hasNumber`: `'{title} must have at least 1 number'`
   * `hasSpecial`: `'{title} must have at least 1 special character'`

**Result:** 

```javascript
{           
message: '',
minimum: config.minimum,
minimumBonus: config.minimumBonus,
score: {
    value: 0,
    isMinimum: false,
    hasLower: false,
    hasUpper: false,
    hasNumber: false,
    hasSpecial: false,
    isBonus: false,
    strength: 0
}
```

- `result.message`: The strength of the string based on points.
   * 0: 'Very Weak',
   * 1: 'Weak',
   * 2: 'Better',
   * 3: 'Almost',
   * 4: 'Acceptable',
   * 5: 'Strong',
   * 6: 'Very Strong'
- `result.minimum`: The assigned minimum length
- `result.minimumBonus`: The assigned minimum bonus length
- `result.score.value`: The calculated points
- `result.score.isMinimum`: Length >= minimum
- `result.score.hasLower`: Has at least one lower case character
- `result.score.hasUpper`: Has at least one upper case character
- `result.score.hasNumber`: Has at least one number
- `result.score.hasSpecial`: Has at least one special character
- `result.score.isBonus`: Length >= minimum bonus length
- `result.score.strength`: The strength percentage 0% to 100%


**Message:** `'{title} did not pass the strength test.'`

###### Example:

```javascript
var rule = {
    strength: {
        min: 8,
        bonus: 10
    }
};
var result = approve.value('Some Text 123', rule);
```

---

### Remember

You can pass multiple tests with your rules object:

```javascript
var rule = {
    required: true,
    format: /^[A-Za-z]+$/,
    min: 5,
    max: 20
};
```