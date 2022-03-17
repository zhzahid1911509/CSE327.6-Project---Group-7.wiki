## Coding Standards (PHP)

**What is Coding Standard?**<br>
Coding standards are collections of coding rules, guidelines, and best practices.

### Basic Coding Standards of PHP
***
**1. Naming Conventions**
* **Variable Naming:** Variables can be named in 'camelCase' format. Example -<br>
`<?php
$firstNumber, $secondNumber
?>`
* **Function Naming:** Functions should be named using small letters and separated by underscores. Example -<br>
`<?php 	
function my_first_function( $passingParameter ) { [...] } 
?>`
* **Class Naming:** Classes should be named using capitalized words with proper use of underscores. Example -<br>
`<?php class My_First_Class { [...] } ?>`
* **Constant Naming:** Constants should always be all-uppercase, with underscores to separate words. Example - <br>
`<?php 	
define( 'PATTERN_MATCH_EMAILADDRESS', true ); ?>`

**2. Indentation**
* For the purpose of indentation, Real Tabs should be used instead of spaces. Because it ensures the reflection of logical structure and clients access flexibility.
* When the array contains more than one element, then each array element should start on a new line. Example -<br> 
`<?php`<br>
`[tab]$array[0]   = 'someValue1';`<br>
`[tab]$array[1]   = 'someValue2';`
* Using comma after the last array element is recommended because it makes it easier to change the order of the array, and makes for a cleaner difference when new items are added. Example - <br>
`$my_array = array(`<br>
`[tab]'item1'  => 'somevalue1',`<br>
`[tab]'item2'  => 'somevalue2',`<br>
`[tab]'item3'  => 'somevalue3',`<br>
`);`
* For switch structures case should indent one tab from the switch statement and break one tab from the case statement. Example - <br>
`switch ( $type ) {`<br>
`[tab]case 'condition1':`<br>
`[tab][tab]some_function_1();`<br>
`[tab][tab]break;`<br>
`[tab]case 'condition2':`<br>
`[tab][tab]some_function_2();`<br>
`[tab][tab]break;`<br>
}`

**3. Control Structures**
* Control statements should have one space between the control keyword and the opening parenthesis, to distinguish them from function calls.
It is recommendable to always use curly braces even in situations where they are technically optional. Having them increases readability and decreases the likelihood of logic errors being introduced when new lines are added. Example - <br>
`<?php`<br>
`if ((condition1) || (condition2)) {`<br>
    `[tab]action1;`<br>
`} elseif ((condition3) && (condition4)) {`<br>
    `[tab]action2;`<br>
`} else {`<br>
    `[tab]defaultaction;`<br>
`}`<br>
`?>`

**4. Function Calls**
* Functions should be called with no spaces between the function name, the opening parenthesis, and the first parameter; spaces between commas and each parameter, and no space between the last parameter, the closing parenthesis, and the semicolon. Example - <br>
`<?php`<br>
`$variable = function($input1, $input2, $input3);`<br>
`?>`
* To support readability, parameters in subsequent calls to the same function/method may be aligned by parameter name. Example - <br>
`<?php`<br>
`$this->callSomeFunction('parameter1', 'second',        true);`<br>
`$this->callSomeFunction('parameter2', 'third',         false);`<br>
`$this->callSomeFunction('parameter3', 'verrrrrrylong', true);`<br>
`?>`

**5. Formatting SQL Statements**
* It is recommendable to break into several lines and indent if it is sufficiently complex to warrant it while formatting SQL statements. 
* It is better that the particular SQL commands are written with upper-case letters. Example - <br>
`<?php`<br>
`$query = "SELECT count(*),`Column1`,`Testing`, `Testing Three` FROM `Table1``<br>
    `WHERE Column1 = 'testing' AND ( (`Column2` = `Column3` OR Column4 >= NOW()) )`<br>
    `GROUP BY Column1 ORDER BY Column3 DESC LIMIT 5,10";``<br>
`?>`