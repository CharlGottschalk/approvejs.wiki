# ApproveJs
#### A simple validation library that doesn't interfere
![version 0.0.4](https://img.shields.io/badge/version-0.0.4-green.svg)

When I say, doesn't interfere, I mean it doesn't attach itself to input change events or form submit events. It also doesn't manipulate the DOM for you by automatically displaying errors.

ApproveJs exposes a single method, `value()` and leaves you to decide when a value is validated and how errors are displayed.

Using ApproveJs, you can automate validation however you please.

Personally, I use [Vue.js](http://vuejs.org/guide/events.html) and use bindings to handle when validation occurs and display any errors.

If you like to be in control or have a little OCD like me, ApproveJs is for you.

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