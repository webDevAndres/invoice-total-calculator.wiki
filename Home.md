# Welcome to the invoice-total-calculator wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title></title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html for this app contains a drop-down list, text boxes for entering and displaying the information and a button. The drop-down list will have the types of customers that can be selected. Each customer has a different value that will be used by JS to choose the correct discount percent.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`switch statment`](https://www.w3schools.com/js/js_switch.asp)
[`break statement`](https://www.w3schools.com/js/js_break.asp)
[`return`](https://www.w3schools.com/jsref/jsref_return.asp)
[`parseFloat()`](https://www.w3schools.com/jsref/jsref_parsefloat.asp#:~:text=The%20parseFloat()%20function%20parses,number%2C%20not%20as%20a%20string.)
[`toFixed()`](https://www.w3schools.com/JSREF/jsref_tofixed.asp)
***

The Javascript for this web application contains a $ function that returns the element with the id that is passed to the function. 

Next up is the calculateDiscountPercent function expression that will calculate the discount percent for each customer type. This function takes two parameters that will carry the customerType and the invoiceSubtotal. These will be used by a switch statement to determine the discount. At the beginning of this function a variable called discountPercent is created that holds a discount of zero. Then, a switch statement will use the customerType to determine which case should run. If the customerType is case r then the calculation for that case runs. There will be different discounts based on the invoiceSubtotal and which type of customer it is. For instance, if the customer is a regular customer and the invoice subtotal is less than 100 then they will get a 10% discount, if the invoiceSubtotal is greater than or equal to 100 and less then 250 the discount is increased to 20% and so on. Take notice of the break statement in each of the cases, this causes the the JS to break out of the switch statement. Lastly the discountPercent is returned.

The processEntries function expression is the event handler for the click event of the calculate button. At the top of this function, three variables are declared that will be used as the function processes. First, the value properties for the customer type and the invoice subtotal are stored in variables. For the subtotal the `parseFloat` method is called to convert the subtotal amount to a decimal. Then it is reloaded into the subtotal textbox with the `toFixed` method of the number object called on the invoiceSubtotal.

At the bottom of the file, the window.onload function attaches the event handlers to the events.