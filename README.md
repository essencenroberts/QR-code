# Frontend Mentor - QR code component solution

This is my solution to the QR code component challenge on Frontend Mentor. Frontend Mentor challenges help developers practice by building real world designs from scratch.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Screenshot

![](./images/screenshot-QRcode.png)

### Links

- Solution URL: [Add solution URL here](https://github.com/essencenroberts/QR-code)
- Live Site URL: [Add live site URL here](https://essencenroberts.github.io/QR-code/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

This project taught me a lot about small CSS details than can throw off an entire layout. Some of the big lessons:

The universal (*) selector applies to every single element, not just the page background. I had set a pbackground color on * thinking it would just color the page. Instead, every element including my paragraphs painted it's own background, which created weird boxes around my text instead of one clean card. The fix was to only set the bakground on body, and let the ard's own white background stad out on top of it.

```html
<h1>Some HTML code I'm proud of</h1>
```
```css
body {
  background-color: var(--Slate-300);
}

Images need explicit sizing or they;ll render at their orginal huge file size.

img {
  width: 100%;
  height: auto;
  border-radius: 10px;
}

.imagecontainer {
  display: block;
}
```

### Continued development

I will keep practicing:
- Flexboc and Grid for more complex layouts
- Accessibility basics like alt text and ARIA attributes on every project moving forward

