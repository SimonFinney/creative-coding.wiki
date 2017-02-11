Now it’s time to experiment with everything we’ve just learned about animating UI. Let's focus on adding and removing .reminder-item {} elements for this task.

Use the .show {} and .hide {} classes to trigger animations on the todo items as they enter and leave the page. 

Here are some examples of what you can do:

```css
/** Article animations **/
article {
  transition: transform 1s;
  transform: scale(0);
}

article.show {
  transform: scale(1);
}

article.hide {
  animation: slide-away 1s;
  opacity: 0;
}


@-webkit-keyframes slide-away {
  from {
    transform: translateY(0);
    opacity: 1;
    display: block;
  }
  to {
    transform: translateY(-300px);
    opacity: 0;
    display: none;
  }
}


```

**Go nuts!**
