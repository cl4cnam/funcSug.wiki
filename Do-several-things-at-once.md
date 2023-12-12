In this tutorial, we are going to do several things in the same time.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `severalAtOnce`, `severalAtOnce.html`, `severalAtOnce.fg`.
Copy the files [ducks.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/ducks.mp3), [birds.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/birds.mp3), [barking.mp3](https://github.com/cl4cnam/funcSug/raw/main/docs/tuto/playSounds/barking.mp3) into the directory `severalAtOnce`.

## Write the program

Write these lines into `severalAtOnce.fg`:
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

#### First part
```gdscript
parallel ||
	playSoundFile('ducks.mp3')
||
	playSoundFile('birds.mp3')
||
	playSoundFile('barking.mp3')
```

In this part, all the sounds are played at once. They start at the same time. This first part is called a '**parallel construct**'.

#### Second part
```gdscript
displayNewMessage('The End')
```

> [!NOTE]
> The second part is executed only when the first part is finished (as usual).
