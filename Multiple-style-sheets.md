### Option 1: multiple references in HTML
with this code in `<head>`:
```html
<link rel="stylesheet" href="main.css">
<link rel="stylesheet" href="custom.css">
```
the style within `custom.css` will be prioritized, since it is included last. 

For example
#### main.css
```css
body {
  color: black;
  background-color: white;
}
```
#### custom.css
```css
body {
  background-color: red;
}
```
will result in a red background and black font color

### Option 2: SCSS include
For this option you only have to include the custom style sheet in your html.
Adding
```css
@import 'main';
```
at the beginning of a scss file will add the contents of the `_main.scss` file at the beginning of the file after processing. Then the style within the scss file will just override already existing properties from the `_main.scss` file, like in `option 1`

I would suggest reading just this site that covers the [basics of scss](https://sass-lang.com/guide)
