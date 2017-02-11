# Cause and effect

> Cause and effect can illustrate to the user the potential effects of their actions.

As we learned earlier can use animation to illustrate cause and effect, so we’re going to focus on conveying cause and effect in this exercise.

Many of the elements on this Todo prototype will be given the classes ‘.show’ or ‘.hide’, by clicking on different elements.

```css
div.show {}
div.hide {}
```

We’ve taken care of the javascript side of this - what we want you to do is create different animations based on these two classes, ‘.show’ and ‘.hide’, on different elements on the page. 

**For example, clicking on the hamburger icon with the class .sidebar—toggle {} adds the class .show {} to the sidebar**
```css
.sidebar.show {}
```

## Part 2.1 Conveying cause and effect

We can use these classes to activate different CSS animations based on whether an element is shown. For example, if I want my sidebar menu to slide in from the left, I can use the .show class along with the .sidebar.

First, sketch out your animation trajectory.

In order to achieve this - we’ll apply animations to the two classes:
‘.sidebar.show’ and ‘.sidebar.hide’ 

**Let's create a keyframe animation, so that when the sidebar hides, we’ll make it transform on the X axis, the negative value of the sidebar's width (300px):**

```css
@-webkit-keyframes slide-out {
  from {
    transform: translateX(0px);
  }
  to {
    transform: translateX(-300px);
  }
}

.sidebar.hide {
  animation: slide-out 1s;
}
```

You may notice that once the transition completes, the sidebar jumps back to its original placement. 

### Remember:
*Animations help us to animate between these values, but ultimately they do not set them. We need to think about a start and end position for the sidebar, and explicitly define them in our .sidebar {} classes, as well as in our keyframes.*

So in our case, we need to set a value in .sidebar.hide {} as our final position of the sidebar, after the hide animation has completed.

```css
.sidebar.hide {
  animation: slide-out 1s;
  transform: translateX(-300px);
}
```

We also want to have the sidebar hidden as default, so let's apply a transform to the .sidebar {} selector:

```css
.sidebar{
  transform: translateX(-300px);
}
```

Now we can do the same animation for showing the sidebar, except in reverse (animating from translateX(-300px) to translateX(0px)):

```css

@-webkit-keyframes slide-in {
  from {
    transform: translateX(-300px);
  }
  to {
    transform: translateX(0px);
  }
}

.sidebar.show {
  animation: slide-in 1s;
  transform: translateX(0px);
}
```

(Notice that we included the final value for translateX() as a property in the .sidebar.show {} selector.)

## Part 2.2 Hinting at cause and effect

We’ve now shown and hidden the sidebar with some nice keyframe animations, great!

Cause and affect in animation can also be used to hint to the users the potential results of their actions.

Let’s create a hover transition that indicates to the user that the sidebar will be made visible when they click on the button. 


```css
/** Sidebar hover hint  **/
.sidebar:not(.show):hover {
  transform: translateX(-290px);
}
```
Note: we use the ':not()' pseudo-selector to omit the hover effect when the sidebar is expanded, by specifying the class .show {}.

