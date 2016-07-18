Sometimes you may need a custom test that is not available in ApproveJs. 
Here is how you can extend the ApproveJs tests with your own.

An ApproveJs test is just an object with two required properties and one required method.

Let's create a new test that checks whether a value starts with a certain string and ends with another.

Start by instantiating a new object:

```javascript
var myTest = {};
```

Your test **MUST** have the following two properties:

`expects` - Expects is either false, if your test expects no paramaters, or an array of strings with the names of the expected parameters. For example:

Our new test will expect two parameters. `startsWith` and `endsWith`. Let's add them:

```javascript
var myTest = {};
// Add the parameters we expect
mysTest.expects = [
   'startsWith',
   'endsWith'
];
```

The next required property is `message`, which will hold the default error message to return if a value fails our test.

```javascript
var myTest = {};
// Add the parameters we expect
mysTest.expects = [
   'startsWith',
   'endsWith'
];
// Add the default error message
myTest.message = '{title} must start with {startswith} and end with {endsWith}!';
```

_You'll notice three placeholders in the message. You can read more about that at [test results](Test-Results)._

Great, now we only need the required method that will perform our test when called by ApproveJs, `validate()`. ApproveJs will automatically call this function when testing a value against our test, and pass the value being tested as the first paramater, and the expected parameters as properties of an object, as the second parameter.

```javascript
var myTest = {};
// Add the parameters we expect
mysTest.expects = [
   'startsWith',
   'endsWith'
];
// Add the default error message
myTest.message = '{title} must start with {startswith} and end with {endsWith}!';
// Add the required validation method
myTest.validate = function(value, pars) {
 return value.startsWith(pars.startsWith) && value.endsWith(pars.endsWith);
};
```

And that's it. Now we can add the test to ApproveJs. That's easy too, thanks to the `addTest()` method. 

The `addtest()` method expects two parameters:

The first parameter is the test object, like the one we just created, and the second parameter is the name of the test, as it will be accessed by a [rules](Validating-Values#the-rules-object) object.

```javascript
var myTest = {};
// Add the parameters we expect
myTest.expects = [
   'startsWith',
   'endsWith'
];
// Add the default error message
myTest.message = '{title} must start with {startswith} and end with {endsWith}!';
// Add the required validation method
myTest.validate = function(value, pars) {
   return value.startsWith(pars.startsWith) && value.endsWith(pars.endsWith);
};
// Add the test to ApproveJs
approve.addTest(myTest, 'myTest');
```

Awesome! Now we can use our new test:

```javascript
// Let's instantiate a rules object.
var rule = {
   myTest: {
      startswith: 'Hello',
      endsWith: 'world'
   }
};
// Let's test a value with our new test.
var result = approve.value('Hello crazy world', rule);
```

---

That was simple, but what if we want to return more detail? For instance, the built in [`strength`](Built-In-Tests#strength) test returns a score object with the test result.

Well that's easy. Your `validate()` function can simply return an object, which ApproveJs will merge with the result object of the main `approve.value()` function.

However, for it to work properly, your object **MUST** have the following.

`valid` - ApproveJs needs to know whether your test succeeded or not, so you need to set this property to `true` if it succeeded or `false` if it failed.

`getErrors()` - Must return an array of strings. ApproveJs will automatically call this method on your object to retrieve any errors, if your test failed and merge the errors with the main result object. Within this function, you can do whatever to determine the errors and return the array.

Let's create a new test that checks an answer to the question, "Who is the best Star Trek captain?", and have it return an object instead of a boolean.

```javascript
var myTest2 = {};
// We don't expect any parameters
mysTest2.expects = false;
// Add the default error message
mytest.message = 'Wrong! The correct answer for {title} is Captain Picard.'; // Guys, please don't kill me if you disagree.
// Add the required validation method
mytest.validate = function(value, pars) {
   var result = {
      valid: true,
      level: 'Boss',
      getErrors: function() {
         var errors = [
            'You are not welcome here!',
            'Please leave!',
            'Do not return!'
         ];
         // Remember, you can use any logic inside this method to determine the errors, as long as you return an array of strings.
         return errors;
      }
   };
   if (value.indexOf('picard') < 0)
   {
      result.valid = false;
      result.level = 'Idiot';
   }
   return result;
};
// Add the test to ApproveJs
approve.addtest(myTest2, 'myTest2');
```

Now let's test a value:

```javascript
// Let's instantiate a rules object.
var rule = {
   myTest2: true
};
// Let's test a value with our new test.
var result = approve.value('Captain kirk', rule);
// Did we pass the test?
if (!result.approved) {
   // Nope we failed. Let's log the errors.
   result.each(function(error) {
      console.log(error);
   });
   // Let's just alert the level of this answer as well.
   alert('You are an ' + result.level);
}
```

Notice how the level property of the custom test's result, was merged with the main result. Neat!.

And that's it. If you want more detail, you can have a look at the `strength` test located in `src/approve.strength.js`.
