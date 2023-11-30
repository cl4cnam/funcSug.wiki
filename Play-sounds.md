In this tutorial, we are going to play sounds, multiple sounds in the same time.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `playSounds`, `playSounds.html`, `playSounds.fg`.
Copy the files [ducks.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/ducks.mp3), [birds.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/birds.mp3), [barking.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/barking.mp3) into the directory `playSounds`.

## Write the program

Write these lines into `playSounds.fg`:
```gdscript
parallel ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')

displayNewMessage('The End')
```

### Explanation

The program is made up of two parts:
```gdscript
parallel ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')
```
and
```gdscript
displayNewMessage('The End')
```

> [!NOTE]
> The second part is executed only when the first part is finished (as usual).

The first part is a block (that I called '**`parallel` construct**'):
```gdscript
parallel ||
	block1
||
	block2
||
	block3
```
executes "block1", "block2" and "block3" in **parallel** (just logical parallelism).

> [!NOTE]
> Beware that the '**`parallel` construct**' finished only when *all* the three blocks are finished.

So when you load `playSounds.html`, here is the timeline:

![timeline2](https://github.com/cl4cnam/funcSug/assets/40176886/7d2e9473-f553-431a-b403-b43a3057d9f6)

#### Variant #1
If you change a little the program (add `exitAfter 2 finished` just after the `parallel` word):
```gdscript
parallel exitAfter 2 finished ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')

displayNewMessage('The End')
```
when the two blocks that finished first (`playSoundFile('barking.mp3')` and `playSoundFile('ducks.mp3')`) are finished,<br>
all the remaining blocks (in this case, just `playSoundFile('birds.mp3')`) are discontinued and the `parallel` construct finishes.<br>
So that the 'The End' message is displayed. Here is the timeline:

![timeline3](https://github.com/cl4cnam/funcSug/assets/40176886/b2beffe7-4097-4306-b3bb-edcc2879d4ea)

#### Variant #2
If you change again a little the program (put `exitWith branch 3` just after the `parallel` word):
```gdscript
parallel exitWith branch 3 ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')

displayNewMessage('The End')
```
when the third (in order of writing) block (`playSoundFile('barking.mp3')`) is finished,<br>
all the remaining blocks (in this case, `playSoundFile('ducks.mp3')` and `playSoundFile('birds.mp3')`) are discontinued and the `parallel` construct finishes.<br>
So that the 'The End' message is displayed. Here is the timeline:

![timeline4](https://github.com/cl4cnam/funcSug/assets/40176886/249cf35a-30f9-4146-93d2-cea7db5c0741)
