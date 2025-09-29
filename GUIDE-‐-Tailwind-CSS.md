## Help
* Works similarly to the usual style tags you'd see in a HTML application, albeit with the following key differences:
  * It is situated within a pair of curly brackets "`{}`" after declaring a `className` attribute in a HTML tag.
  * It is usually set up as a string
    * This can be produced with "`" to accommodate for variable-related CSS styling
  * A lot of conventions are unique from the usual HTML styling, so please be aware of that (see the link at the bottom of this section for more information)!
```
<div className={`text-slate-800 bg-white`}>
```
instead of:
```
<div style="color: rgb(30 41 59); background-color: white;">
```
  * Variants do exist and can be activated by using `[INSERT VARIANT]:` to the start of a CSS element
    * Below is code for an element that has white text which turns red when hovered over:
```
<div className={`text-white hover:text-red-600`}>
```
* Everything you should know should be accessible here: [https://tailwindcss.com/](https://tailwindcss.com/)
  * Another useful link is the following for identifying Tailwind CSS-specific terms (such as the colours): [https://tailscan.com/tailwind](https://tailscan.com/tailwind)