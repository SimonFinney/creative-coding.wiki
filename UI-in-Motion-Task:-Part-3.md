# Guide the user

We’ve now shown and hidden the sidebar with some nice keyframe animations, great!

We can guide the user by hinting to them the potential results of their actions.

Let’s create a hover transition that indicates to the user that the sidebar will be made visible when they click on the button. 


```css
/** Sidebar hover hint  **/
.sidebar:not(.show):hover {
  transform: translateX(-290px);
}
```
Note: we use the ':not()' pseudo-selector to omit the hover effect when the sidebar is expanded, by specifying the class .show {}.

