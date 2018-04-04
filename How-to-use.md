### How it works
the layout file containing the `<head>`, footer, and navbar is saved in `_layouts/`. All `.html` files starting with
```
---
layout: default
title: [TITLE]
---
```
will be wrapped in it.

> Be careful what file encoding you use. `UTF-8 with BOM` will NOT work. 
> I would suggest using `UTF-8`.
