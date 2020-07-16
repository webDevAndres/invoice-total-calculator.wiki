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

 The Html for this app contains a drop-down list, text boxes for entering and displaying the information and a button. The drop-down list will have the types of customers that can be selected. Each customer has a different value that will be used by the JS choose the correct discount percent.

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
***

The Javascript for this web application contains a $ function that returns the element with the id that is passed to the function. The second function expression isPrime checks to see if a number is prime. This function takes a parameter called prime number, this number is passed as an argument to the isPrime function in the getPrimeNumbers event handler. To determine if a number is prime, the parameter is stored in a variable called number. Then another variable called prime is created with a boolean value of true. Now that the variables are set, a for loop can be used to determine if a number is prime. A prime number has no factors other than one and itself. The for loop is used to test the number variable against each of the possible factors that is less than the value of the number starting with two. If the number has a remainder of zero when compared to the counter than it is not a prime number and the prime variable will be set to false and the `break statement` "jumps out of the loop" and the result is returned using the `ternary operator`. The returned value will depend on whether the prime variable is true or false. If it it is still true then the prime number will be returned otherwise, the prime variable was switched to false because the number was not a prime and the returned value will be zero and stored in the returnedNumber variable of the getPrimeNumbers function.

The getPrimeNumbers function expression is the event handler for the click event of the calculate button. The first line of code is the number that the user put in the text box. The second line is a variable that will contain the list of prime numbers, then a variable that keeps track of the count and finally a variable that will be used to store the value of the returnedNumber from the isPrime function. After the variables are set, the for loop passes the numbers, starting with two to the isPrime function to check if the number is prime while the count is less than the number variable. Once they isPrime function does its thing it returns a value that is stored in the returnedNumber variable. Then if the returned number is not equal to zero update the primeList variable with the current primeList plus the returnedNumber, a space and update the primeCount variable by one. If the returned number is equal to zero then the primeCount and current list is displayed.

At the bottom of the file, the window.onload function attaches the event handlers to the events.