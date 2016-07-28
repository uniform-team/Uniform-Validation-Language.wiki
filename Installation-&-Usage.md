#### Contents:
[Client-Side](#client-side)

[Server-Side](#server-side)


# Client-Side

The client-side validation can be used as a plug and play system. Simply include the two lines to the HTML file:
```html
<script src="path/to/uniform.js"></script>
<script>uniform.options.href("path/to/script.ufm");</script>
```

## Form Submission

Form submission is handled the same way it is in standard HTML. Uniform will automatically check that the submitting **<form>** tag is valid, and if so, it will submit the data in a format that the server validator expects. 

In the example below, when the user clicks the "Submit" button, the system automatically checks that **myForm** is valid, and if so, submits the checkbox (and any other inputs) as a **POST** request to **/submit**.

```html
<form id="myForm" method="POST" action="/submit">
    <input name="chkBox" type="checkbox" />
    ...
    <button type="submit">Submit</button>
</form>
```

## AJAX Submission

In single-page applications and often many other use cases, it becomes necessary to build an HTTP request directly in JavaScript and send it asynchronously without navigating the browser to a different page. To support this requirement, Uniform can be submitted as an AJAX request. This can be done using the **uniform.submit.ajax()** function.

```javascript
var options = { method: "POST", url: "/submit" };

uniform.submit.ajax(options).then(function (res) {
    // Handle success
}, function (err) {
    // Handle error
});
```

The AJAX function is given an options object which should align to the format of the options in jQuery's **$.ajax()** call. Behind the scenes, all the **uniform.submit.ajax()** function does is replace the **options.data** value with Uniform data to submit, and then calls **\$.ajax()** to send the request.

This does _not_ check if a form is valid. This decision was made because AJAX requests are often built ad hoc for a particular kind of action which was probably hidden from the user and may not have any kind of **<form>** tag existing on the page to validate. Because of this, the **uniform.submit.ajax()** function does not check if anything is valid on the client. If the developer wanted such behavior, then he/she could simply check before sending the request like so:

```javascript
if ($("#rootForm").ufm().valid()) {
    var options = { method: "POST", url: "/submit" };
    
    // Send AJAX request
    uniform.submit.ajax(options).then(function (res) {
        // Handle success
    }, function (err) {
        // Handle error
    });
} else {
    // Handle invalid form
}
```

It is considered a best practice to check the form for validity before submitting it, as it provides a better user experience for the client and allows them to fix the error more easily. However, in many scenarios it is not always practical to do so, therefore the client will have to depend on the server to notify it of any validation errors that have occurred.

# Server-Side

To install Uniform on the server and use it to validate client data, use Node Package Manager (NPM). Install NodeJS (NPM should come with it) and then open a terminal and navigate to the root directory of the server code. Then simply run:

```
$ npm install uniform-validation
```

This will install the server-side package in the current directory. It can now be used by any Node server in the same directory. In order to run the validator, it must be required and called. 

The following code sample shows a simple blueprint for running the Uniform validator against a request.
```javascript
var express = require("express");
var validate = require("uniform-validation");
var app = express();

// Generate middleware for UFM script and main selector
var validator = validate({
    path: <ufm-script>,
    main: <main-selector>
});

// On POST request
app.<verb>(
    // To this url
    <submit-url>,
    // Use the file at <ufm-script> with <main-selector>
    validator,
    // If <main-selector> was valid, run this code
    function (req, res) {
        res.end("Valid!"); // Successful
    },
    // If <main-selector> was NOT valid (or had an error),
    // run this code. MUST define all four params for Express
    // to run this correctly
    function (err, req, res, next) {
        res.end("Invalid!"); // Failed
    }
);
```

A filled-in example of this blueprint follows. When a **POST** request is sent to **/car/submit**, it is validated against the Uniform script residing at **car/car.ufm** to see if the **\$("\#rootForm")** selector is valid. If so, it will respond with the text "Valid!", otherwise it will respond with "Invalid!"

```javascript
var express = require("express");
var validate = require("uniform-validation");
var app = express();

// Generate middleware for UFM script and main selector
var validator = validate({
    path: "car/car.ufm",
    main: "#rootForm"
});

// On POST request
app.post(
    // To this url
    "/car/submit",
    // Validate against "car/car.ufm" with "#rootForm"
    validator,
    // If $("#rootForm") was valid, run this code
    function (req, res) {
        res.end("Valid!"); // Successful
    },
    // If $("#rootForm") was NOT valid (or had an error),
    // run this code. MUST define all four params for Express
    // to run this correctly
    function (err, req, res, next) {
        res.end("Invalid!"); // Failed
    }
);
```
