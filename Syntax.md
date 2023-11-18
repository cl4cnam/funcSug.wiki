FuncSug syntax is similar to that of Python, with a few differences:
* You have to declare all variables: `var myVariable`
* To do an assignment: `myVariable := myValue`
* Test of equality is made with a single `=`: `if myFirstValue = mySecondValue`
* Booleans are `true` and `false`
* All indentations are made of one tab per indent
* All block can be labeled with `@myLabel`
	```gdscript
	while true: @myLabel
		...
	```
* New syntax for parallel branch:
	```gdscript
	parallel ||
		...
	||
		...
	```
* You can include JavaScript snippet with 'js' block:
	```gdscript
	js (var1,...,varN):
		JavaScript_instruction
		...
		JavaScript_instruction
	```
	`var1,...,varN` are variables that you want to transfer from FuncSug to JavaScript<br>
	or
	```gdscript
	myVariable := js (var1,...,varN):
		JavaScript_instruction
		...
		JavaScript_instruction
		return JavaScript_expression
	```
