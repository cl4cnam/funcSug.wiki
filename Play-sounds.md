In this tutorial, we are going to play sounds, multiple sounds in the same time.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `playSounds`, `playSounds.html`, `playSounds.fg`.
Copy the files `ducks.mp3`, `birds.mp3`, `barking.mp3` into the directory `playSounds`.

## Write the program

Write these lines into `playSounds.fg`:
```
parallel ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')

displayNewMessage('The End')
```

### Explanation

This block (that I called '`parallel` construct'):
```gdscript
parallel ||
	block1
||
	block2
||
	block3
```
executes "block1", "block2" and "block3" in parallel (just logical parallelism). Beware that it finished only when all the three blocks are finished.

So when you load `playSounds.html`, here is the timeline:

![timeline2](https://github.com/cl4cnam/funcSug/assets/40176886/7d2e9473-f553-431a-b403-b43a3057d9f6)

#### Variant #1
If you change a little the program (add `exitAfter 2 finished` just after the `parallel` word):
```
parallel exitAfter 2 finished ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')

displayNewMessage('The End')
```
when the two blocks that finished first (`playSoundFile('barking.mp3')` and `playSoundFile('ducks.mp3')`) are finished,<br>
all the remaining blocks are discontinued and the `parallel` construct finish.<br>
So that the 'The End' message is displayed. Here is the timeline:

![timeline3](https://github.com/cl4cnam/funcSug/assets/40176886/b2beffe7-4097-4306-b3bb-edcc2879d4ea)
