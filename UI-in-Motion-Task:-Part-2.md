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

In order to achieve this - we’ll apply transitions to the two classes:
‘.sidebar.show’ and ‘.sidebar.hide’ 

**Let's set transform values, so that when the sidebar hides, we’ll make it transform on the X axis, the negative value of the sidebar's width (300px):**

```css
.sidebar.hide {
  transform: translateX(-300px);
}
```

We also want to have the sidebar hidden as default, so let's apply a transform to the .sidebar {} selector:

```css
.sidebar {
  transform: translateX(-300px);
}
```

Now we can do the same transform for showing the sidebar, except in reverse (animating from translateX(-300px) to translateX(0px)):

```css
.sidebar.show {
  transform: translateX(0px);
}
```

The sidebar's toggling as we'd expect it, but without the nice transitions. Let's add a transition to the .sidebar {} selector so that it always transitions transforms:

```css
.sidebar.show {
  transition: transform 1s;
  transform: translateX(0px);
}
```

(Notice that we included the final value for translateX() as a property in the .sidebar.show {} selector.)