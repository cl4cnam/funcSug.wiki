In the previous tutorial, we played sounds. Those are palpable actions. Now, we are going to do non-palpable actions: we are going to **wait**. You think they aren't actions. Well, say they're passive actions.

So, as in the previous tutorial, we are going to do these passive actions in parallel. We are going to **wait** in parallel.

> [!NOTE]
> This tutorial presents not a useful program per se but it's useful to understand how to do many useful programs ;). Don't skip it.

## Prepare your environment

Do as in [Hello World](Hello-World) tutorial except that you change the names: `playWaits`, `playWaits.html`, `playWaits.fg`.

## Write the program

Write these lines into `playWaits.fg`:
```gdscript
parallel ||
	awaitHumanText()
||
	waitSeconds(15)

displayNewMessage('The End')
```

As in the previous tutorial, the program is made up of two parts:
```gdscript
parallel ||
	awaitHumanText()
||
	waitSeconds(15)
```
and
```gdscript
displayNewMessage('The End')
```

The first part finishes only when **both** branches (`awaitHumanText()` **and** `waitSeconds(15)`) are finished.
That is, when:
- the user has entered a text
- **and** 15 seconds has elapsed since the program started

So when you load `playWaits.html`, here is the timeline (if the user has entered a text before 15 seconds):

![timeline2B](https://github.com/cl4cnam/funcSug/assets/40176886/22b9930f-8504-402c-bf5a-c03df0ddd64f)

And here is the timeline if the user finishes to enter her/his text after 15 seconds:

![timeline2B_2](https://github.com/cl4cnam/funcSug/assets/40176886/2888a176-988c-4648-81a5-4a17aa198c57)
