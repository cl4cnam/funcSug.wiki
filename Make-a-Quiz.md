In this tutorial, you'll learn to program a little quiz.

Here is the code:
```gdscript
var total := 0
var rightAnswer := 0

# A simple question.
#===================
def question(p_question, p_rightAnswer):
	
	var answered
	
	displayNewMessage(p_question + '?')
	
	parallel exitAfter 1 finished ||
		answered := awaitHumanText()
	||
		waitSeconds(10)
		displayNewMessage('Too late!')
	
	if answered = p_rightAnswer:
		rightAnswer += 1
		displayNewMessage('Yes !')
	else:
		displayNewMessage('No')
	
	total += 1
	waitSeconds(2)

# A question with a choice between two images
#=============================================
def imageQuestion(p_question, p_image1, p_image2, p_rightAnswer):
	
	var answered
	
	var message := displayNewMessage(p_question + '? ')
	var image1 := displayNewImageIn(p_image1, message)
	var image2 := displayNewImageIn(p_image2, message)
	
	parallel exitAfter 1 finished ||
		answered := parallel exitAfter 1 finished ||
			awaitClickBeep(image1)
			image1.attributes.src
		||
			awaitClickBeep(image2)
			image2.attributes.src
	||
		waitSeconds(10)
		displayNewMessage('Too late!')
		
	if answered.value = p_rightAnswer:
		rightAnswer += 1
		displayNewMessage('Yes !')
	else:
		displayNewMessage('No')
	total += 1
	waitSeconds(2)

# Main program
#===============
question('13 + 28', 13 + 28)
imageQuestion('Click a mushroom', 'flower.jpg', 'mushroom.jpg', 'mushroom.jpg')
question('3 x 8', 3 * 8)
question('5 x 7', 5 * 7)

displayNewMessage('You have answered ' + rightAnswer + ' question(s) rightly (There were ' + total + ' questions)' )
```

Explanation
----------
- Each line that starts with `#` is a comment
- Functions are defined as in Python, but parameters name must start with `p_`
- A `parallel` construct returns the values of all the branches that were not interrupted


