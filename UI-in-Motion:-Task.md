Welcome to the second task, where we'll be applying what we've learned in task one to a real user interface!

We’ve coded up a simple prototype of a To-do list app that we’ll be creating some animations on.

codepen link /  download link


# Exercise 1: Attention

To start out, let’s create a :hover transition for when we hover over the ‘add’ button (the big plus symbol).

I’m going to start by showing you an effect I’m going to create on the plus button. I want the button to get big when the user hovers over it. 

Before I code my animation, I think about the element I will be altering and sketch it out.

Image

While we’re at it, let’s draw the user’s attention to the plus button as the primary action when they first visit the page.

We can use an animation to load in the button and draw the user’s attention.


# Exercise 2: Cause and effect

As we learned earlier can use animation to illustrate to the user the effects of their actions, so we’re going to convey cause and effect to the user in this task.

Many of the elements on this Todo prototype will be given the classes ‘.show’ or ‘.hide’, by clicking on different elements.

`div.show {}
div.hide {}`

We’ve taken care of the javascript side of this - what we want you to do is create different animations based on these two classes, ‘.show’ and ‘.hide’, on different elements on the page. 

Here’s a list of the toggle elements that will trigger show and hide on other elements.

** Toggle the sidebar **
`
    .sidebar—toggle {}
    /** Toggles .show and .hide classes on: **/
    .sidebar {}
`

** Toggle reminders **
`
    .add-reminder {}
    /** Toggles .show and .hide classes on: **/
    .reminder {}
`
