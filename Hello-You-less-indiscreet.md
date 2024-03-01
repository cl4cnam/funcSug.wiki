In the [Hello You](Hello-You) tutorial, we had a robot which asks for your name and then greets you.

This time, five seconds after asking your name, if you haven't answered, it starts to think that it was too indiscreet.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `helloYouEmerProgram`, `helloYouEmer.html`, `helloYouEmer.fg`.

## Write the program

Write these lines into `helloYouEmer.fg`:
```gdscript
displayNewMessage('What is your name?')
parallel exitAfter 1 finished ||
	var theName := awaitHumanText()
	displayNewMessage('Hello, ' + theName + '!')
||
	waitSeconds(5)
	displayNewMessage("Oops, Maybe, I'm being too indiscreet!")
```
### Explanation

```gdscript
parallel ||
	block1
||
	block2
```
executes "block1" and "block2" in parallel (just logical parallelism).

`exitAfter 1 finished` make the parallel group to exit as soon as any branch is finished (discontinuing the other branch).<br>
So, if the user has not answered and 5 seconds have passed, the message 'Oops, I have an emergency! Bye!' is displayed and the first branch is discontinued.<br>
If the user answers within five seconds, the message 'Hello...' is displayed and the second branch is discontinued.

A little diagram might be helpful:

![diagram](https://github.com/cl4cnam/funcSug/assets/40176886/a6819eb1-ea33-4306-b2ba-5cb6f3e495f5)

## Test the program

Do as in [Hello World](Hello-World) tutorial (Don't forget to change 'helloWorld' into 'helloYouEmer').

#### If you don't answer and wait 5 seconds,
> you should get something like this:
>
> ![screenshotIndisc](https://github.com/cl4cnam/funcSug/assets/40176886/f0be2069-cec0-486e-87ce-4ce484ab5a15)

#### If you answer within 5 seconds,
> you should get something like this:
>
> ![helloYou](https://github.com/cl4cnam/funcSug/assets/40176886/39279e22-c2d6-4f14-b062-9da3a288de1d)
