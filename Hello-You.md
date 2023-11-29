In this tutorial, you'll learn to write a "[Hello You](https://wiki.c2.com/?HelloYouInManyProgrammingLanguages)" program, that is, a program that asks for your name and greets you with that name.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `helloYouProgram`, `helloYou.html`, `helloYou.fg`.

## Write the program

Write these lines into `helloYou.fg`:
```gdscript
displayNewMessage('What is your name?')
var theName := awaitHumanText()
displayNewMessage('Hello, ' + theName + '!')
```

## Test the program

Do as in [Hello World](Hello-World) tutorial (Don't forget to change 'helloWorld' into 'helloYou').

You should get something like this:

![helloYou](https://github.com/cl4cnam/funcSug/assets/40176886/39279e22-c2d6-4f14-b062-9da3a288de1d)

[:previous_track_button: Previous tutorial](https://github.com/cl4cnam/funcSug/wiki/Hello-World)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[⏭️ Next tutorial](https://github.com/cl4cnam/funcSug/wiki/Play-sounds)