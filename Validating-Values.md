Validating values with ApproveJs is easy.

To run a test, ApproveJs exposes a single method called `value()`, that requires two parameters. The first parameter is the value you wish to test, and the second parameter is an object containing the rules you wish to test against.

```javascript
approve.value('value', rules);
```

### The rules object:

The rules object is how you will tell ApproveJs to test your value. It is a simple object containing the name of each test to perform as a property, and it's constraints as it's value. For example:

Let's pretend we want to approve a value against the email and required tests. 

```javascript
var rules = {
   required: true,
   email: true
};

var result = approve.value('user@domain.com', rules);
```