General case
------------
Just code:
```gdscript
displayNewMessage('yourMessage')
```

If you want to incorporate your message into another html element
---------------------------------
code:
```gdscript
displayNewMessageIn('yourMessage', theEnclosingElement)
```
`theEnclosingElement` can be a HTMLElement or a CSS selector string.

The new displayed message is a `<p>` HTMLElement with a CSS class `.display` so you can style it in your stylesheet.

> [!NOTE]
> If you've included `lib.css`, it gets a default style like this:

![helloWorld](https://github.com/cl4cnam/funcSug/assets/40176886/ed7b82d0-8deb-4c2d-9ce5-69cbaa5d051a)

If you want to create a HTMLElement (other than `<p>`)
---------------------
code:
```gdscript
displayNewElementIn('yourMessage', theEnclosingElement, typeOfNewElement, doesItScrollIntoView)
```
`typeOfNewElement` has to be a string with the tag name.
`doesItScrollIntoView` has to be a boolean (`true` or `false`).