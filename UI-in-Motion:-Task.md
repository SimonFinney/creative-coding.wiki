# Table of contents
1. [Attention](#exercise-1-attention)
2. [Cause and effect](#exercise-2-attention)
    - 2.1 [Conveying cause and effect](#exercise-21-conveying-cause-and-effect)
    - 2.2 [Hinting at cause and effect](#exercise-22-hinting-at-cause-and-effect)

Welcome to the second task, where we'll be applying what we've learned in task one to a real user interface!

We’ve coded up a simple prototype of a To-do list app that we’ll be creating some animations on.

codepen link /  download link


# Exercise 1: Attention

To start out, let’s create a :hover transition for when we hover over the ‘.add-reminder’ button (the big plus symbol).

I’m going to start by showing you an effect I’m going to create on the ‘.add-reminder’ button. I want the button to get big when the user hovers over it. 

Before I code my animation, I think about the element I will be altering and sketch it out.

Image

**Let's try adding this grow effect to our button, using a transform**

```css
button.add-reminder:hover {
  transform: scale(1.1);
}
```

Looks great! But you may notice that the transform doesn't occur when the mouse leaves the button.

**To fix this, we apply a transition to the parent element**

```css
button.add-reminder {
  transition: transform 1s;
}
```

While we’re at it, let’s draw the user’s attention to the ‘.add-reminder’ button as the primary action when they first visit the page.

We can use an animation to load in the button and draw the user’s attention.

**First I create my keyframes**

```css
@-webkit-keyframes bounce-in {
  from {
    transform: scale(0);
  }
  30% {
    transform: scale(0);
  }
  to {
    transform: scale(1);
  }
}
```

**Then I apply it to my button element**

```css
button.add-reminder {
  animation: bounce-in 1s;
}
```

# Exercise 2: Cause and effect

As we learned earlier can use animation to illustrate cause and effect, so we’re going to focus on conveying cause and effect in this exercise.

Many of the elements on this Todo prototype will be given the classes ‘.show’ or ‘.hide’, by clicking on different elements.

```css
div.show {}
div.hide {}
```

We’ve taken care of the javascript side of this - what we want you to do is create different animations based on these two classes, ‘.show’ and ‘.hide’, on different elements on the page. 

Here’s a list of the toggle elements that will trigger show and hide on other elements.

**Toggle the sidebar**
```css
.sidebar—toggle {}
/** Toggles .show and .hide classes on: **/
.sidebar {}
```

## Exercise 2.1 Conveying cause and effect

We can use these classes to activate different CSS animations based on whether an element is shown. For example, if I want my sidebar menu to slide in from the left, I can use the .hide class along with the .sidebar.

First, sketch out your animation trajectory.

In order to achieve this - I’ll apply animations to the two classes:
‘.sidebar.show’ and ‘.sidebar.hide’ 

**Let's create a keyframe animation, so that when the sidebar hides, I’ll make it transform on the X axis, the negative value of the sidebar's width (300px):**

```css
@-webkit-keyframes slide-in {
  from {
    transform: translateX(-300px);
  }
  to {
    transform: translateX(0px);
  }
}

.sidebar.hide {
  animation: slide-out 1s;
}
```

You may notice that once the transition completes, the sidebar jumps back to its original placement. 

*We need to think about a start and end position for the sidebar, and explicitly define them in our .sidebar {} class.*

The animations help us to animate between these values, but ultimately they do not set them. 

So in our case, we need to set a value in .sidebar.hide {} as our final position of the sidebar, after the hide animation has completed.

```css
.sidebar.hide {
  animation: slide-out 1s;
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

## Exercise 2.2 Hinting at cause and effect

We’ve now shown and hidden the sidebar with some nice keyframe animations, great!

Cause and affect in animation can also be used to hint to the users the potential results of their actions.

Let’s create a hover transition that indicates to the user that the sidebar will be made visible when they click on the button. 


```css
/** Sidebar hover hint  **/
.sidebar:not(.show):hover {
  transform: translateX(-290px);
}
```
Note: we use the ':not()' pseudo-selector to omit the hover effect when the sidebar is expanded, with the class .show {}.


**Toggle reminders**
```css
.add-reminder {}
/** Toggles .show and .hide classes on: **/
.reminder {}
```
