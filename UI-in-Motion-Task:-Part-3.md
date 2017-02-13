# Guide the user

> Animation can be used to guide the user to the next available action.

We’ve now shown and hidden the sidebar with some nice keyframe animations, great!

## 3.1 Hinting on :hover

We can guide the user by hinting to them the potential results of their actions.

Let’s create a hover transition that indicates to the user that the sidebar will be made visible when they click on the button. 


```css
/** Sidebar hover hint  **/
.sidebar.hide:hover {
  transform: translateX(-290px);
}
```