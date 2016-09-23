# What is Uniform?
* Do you spend more time thinking about how to code rather than actually coding?
* Are you frustrated because validating a form in JavaScript makes no logical sense?
* Do you wish you could just tell your computer when the form is valid?

These frustrating moments were the inspiration for creating Uniform.

Uniform is a new computer language that simplifies HTML **\<form>** validation traditionally, written in javascript.

Uniform is the logical solution for form validation. 

# Design Philosophy

The design philosophy of the Uniform language is accurate, efficient, and accessible digital form validation.

* Uniform code should follow natural spoken language
* Think it, don't program it
* Easy to learn and understand, even for non-programmers
* Allow for smarter forms
* Simple in design, but powerful and versatile
* One language serves client and server

The Uniform language allows users to easily set validation rules for HTML web forms and validate them. Additionally, the language allows a means to define relationships between form controls and allow the form to change dynamically based on both user input and the status of other controls. The language is also able to be executed server-side to allow the same piece of Uniform code to validate both the client-side HTML form and the server-side request data without requiring a customized solution for either.

Uniform is the pain-free solution for any web form.

# Example
![html form][html_form]
## Intended Form Logic

The form asks the user to answer two questions:
* Do you have a car?
* If so, what is its make, model, and year?

If the user does not have a car, then the following questions, asking the make, model, and year, are irrelevant. As the form builder, I would like the form to adjust depending on the user's input, hiding or disabling the following three fields. So I would think to myself to add this rule:

* If the check box is not checked, disable the make, model, and year textboxes.


The following HTML markup constructs a web form for the user to fill out.

## HTML Form

```html
<form id="carForm">
  <input name="checkCar" type="checkbox">I have a car</input>
  <div id="subForm">
    Make:  <input name="make"  type="text" /><br />
    Model: <input name="model" type="text" /><br />
    Year:  <input name="year"  type="text" /><br />
  </div>
  <button type="submit">Submit</button>
</form>
```

## Uniform Validation Code

The following code will apply the intended logic defined above:

```
//regular expression variables
@filled: /"."/; //will result to true for any character(s)
@year: /"^[0-9]{4}$"/; //will result to true if compared to a 4 digit number

//root valid statement (#carForm)
valid:  @subForm.valid or
        checkBox equals false;

@subForm {
    valid: 
        make  matches @filled and
        model matches @filled and
        year  matches @year;
}

make {
    enabled: checkBox equals true;
}
model {
    enabled: checkBox equals true;
}
year {
    enabled: checkBox equals true;
}

```

To extract the validity of the entire form in the javascript file, one would simply write the code:
```javascript
$("[name='#carForm']").ufm().valid() //evaluates to boolean
```

Similarly to check to see if the subForm is enabled, one would write:
```javascript
$("[name='subForm']").ufm().enabled() //evaluates to boolean
```

[html_form]: http://i65.tinypic.com/2vjoj6d.png "Html Form"
