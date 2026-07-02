# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [https://github.com/vibesprint/blog-preview-card](https://github.com/vibesprint/blog-preview-card)
- Live Site URL: [https://vibesprint.github.io/blog-preview-card](https://vibesprint.github.io/blog-preview-card)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- CSS transition

### What I learned
Something new I learned was CSS transition property, and how to add transition to an element.
We can specify all the individual properties in one `transition` property or can specify them individually.
A transition basically have 4 components, which are the property which to transition like `width`, the duration
over which to transition, the delay to start the transition after, and timing function.

### Continued development

I had a little difficulty in centering the links button. I added padding on it and also set the width to 100%, which messed up
with the layout, because then the buttons started bleeding into the padding of the main card element. I could have set
`box-sizing` property in CSS, but removing the `width: 100%;` also did the job.

### Useful resources

Useful resources are from MDN and W3Schools.
- [https://www.w3schools.com/css/css3_transitions.asp](https://www.w3schools.com/css/css3_transitions.asp)
- [https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Transitions/Using](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Transitions/Using)

### AI Collaboration

Used Claude when the link button centering was off. Just asked it for directions and by giving hint it solved the problem.

## Author

- Github - [https://github.com/vibesprint](https://github.com/vibesprint)
