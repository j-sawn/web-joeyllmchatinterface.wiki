## Making Pages

NextJS is unique in a sense that it has a live editing option.  You can see changes in real time by visiting your default homepage file (under `[INSERT NAME]/app/page.tsx`).

That being said, it is in **React**, meaning that you can condense both **code** (Javascript/Typescript) and **GUI** (HTML/CSS) in the same file.  You can easily learn React (and by extension, HTML, CSS, and Javascript/Typescript) through sources online (such as [this one](https://www.w3schools.com/REACT/react_getstarted.asp)).

However, if you are lost for time, here is a quick rundown on how your `page.tsx` file should be set up (with references to HTML, CSS, and Vanilla Javascript):

```
// insert any imports here

// establish any interfaces here

export default function [INSERT NAME OF PAGE HERE]() {
  // establish your javascript const variables

  // insert your javascript functions

  return (

    // insert your HTML and CSS here

    // HTML/CSS layout takes a slightly different approach, as seen below:
    
    /*
    <div className=[INSERT ANY NECESSARY CSS STYLING HERE (think of it like how you'd establish CSS styling via the "style=" attribute within a HTML tag]>
      // insert your content here
    </div>
    */
  );
}
```

### Tips and Tricks

If you want to keep your files separate, you can do so by making a separate page, and then importing the page under a variable name.

For instance, if you would like to separate your CSS you can do the following:

[**IN `[INSERT NAME]/app/page.module.css`:**]
```
// insert all CSS styling like you would with an average CSS file:
.message {
  align-self: flex-end;
  color: white;
  background-color: blue;
}
```

[**IN `[INSERT NAME]/app/page.tsx`:**]
```
// first, import the CSS file you made under a variable name (e.g. "styles")
import styles from './page.module.css';

// after this, where your HTMl elements are located, you can now call them via the variable name like so:
<div className={styles.message}>
.
.
.
```