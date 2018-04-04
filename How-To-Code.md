### How it works
the layout file containing the `<head>`, footer, and navbar is saved in `_layouts/`. All `.html` files starting with
```
---
layout: default
title: Title
css: [css, file, names, from, /css/, without, .html]
js: [js, file, names, from, /script/, without, .js]
---
```
will be wrapped in it.<br>
*Note: variables can be left blank when not used*

> Be careful what file encoding you use. `UTF-8 with BOM` will NOT work. 
> I would suggest using `UTF-8`.
