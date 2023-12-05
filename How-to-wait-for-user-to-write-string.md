General case
------------
Just code:
```gdscript
myVariable := awaitHumanText()
```
This displays a new empty box which the user can type in.<br>
As soon as the user has type "enter" key, `awaitHumanText` returns what the user has typed.

If you want to incorporate your box into another html element
-----------------
code:
```gdscript
myVariable := awaitNewHumanTextIn(enclosingElement)
```