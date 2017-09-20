### Data type:
// primitives values in javascript:
// 1. string
// 2. number
// 3. boolean
// 4. NaN
// 5. undefined
// 6. null

operator to check datatype of a variable is "typeof"

***
### Local and Global variable
if variable is created without using var keyword, it's available globally(global variable).
`function run() {
    var temp = '123';
    temp2 = '345';
}

run();
console.log('temp2 = ', temp2);// temp2 is created without using the 'var' keyword. so it is availabel globally
console.log('temp = ', temp); // temp variable is created as a local variable for the function run. so it is not available here.

// NOTE :- ALWAYS USE 'var' KEYWORD WHEN YOU DECLARE A VARIABLE`


## Manipulation by Javascript

	<script type="text/javascript">
        	document.getElementById("changeText").onclick = function() {
            	document.getElementById("text").innerHTML = "This Is Javascript!";
            }

If we need to app;y style, we can't use css property with hyphen e.g: use fontSize instead of font-size
e.g:  <script>
           document.getElementById("changeText").style.fontSize="50px";
        </script>