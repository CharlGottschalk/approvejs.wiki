ApproveJs provides for simple validation. It does not attach itself to forms and inputs automatically and doesn't manipulate the DOM for you. Instead, you are left to handle the validation of a value, and displaying validation errors yourself.

ApproveJs is useful if you like to have control over how validation errors are displayed and when values are validated.

Using ApproveJs you can automate validation using your own mechanisms, like attaching event handlers to inputs yourself, using event bindings from Vue.js or whatever pleases you.

### Getting Started

1. Get the library

   Via Bower:

   ```
   $bower install approvejs
   ```

   Via download:

   [Download](https://github.com/CharlGottschalk/approvejs/releases)
2. Include the library before the end of your `</body>` tag

   ```html
   <script src="approve.min.js"></script>
   ```
3. Now you can approve / validate values

   ```javascript
   var result = approve.value('hello world', {required: true});

   if (result.approved) {
      // Value is approved - do something
   } else {
      // Do something with the errors
      result.each(function(error) {
         console.log(error);
      });
   }
   ```

***
#### More

[[Built In Tests|Built-In-Tests]]

[[Configuring Tests|Configuring-Tests]]

[[Validating Values|Validating-Values]]

[[Test Results|Test-Results]]

[[Adding Your Own Tests|Adding-Your-Own-Tests]]