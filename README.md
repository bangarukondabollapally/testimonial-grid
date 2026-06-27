# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7).

## Table of contents

* [Overview](#overview)

  * [Screenshot](#screenshot)
  * [Links](#links)
* [My process](#my-process)

  * [Built with](#built-with)
  * [What I learned](#what-i-learned)
  * [Continued development](#continued-development)
* [Author](#author)

## Overview

### Screenshot

![](images/screenshot.png)

### Links

* [Solution](https://www.frontendmentor.io/solutions/responsive-testimonials-grid-using-html-and-css-grid-otI2A9d159)
* [Live](https://testimonial-grid-beta-seven.vercel.app/)

## My process

### Built with

* Semantic HTML5 markup
* CSS custom properties
* Flexbox
* CSS Grid
* Responsive Design
* Google Fonts (Barlow Semi Condensed)

### What I learned

This project helped me become more comfortable with **CSS Grid** by building a more complex, non-uniform layout using `grid-template-areas`. Compared to my previous Grid project, I relied much less on manual positioning and let Grid handle the overall structure.

Used `grid-template-areas` to create the desktop layout while simplifying the mobile version by resetting the grid to a single column:

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    grid-template-areas:
        "purple purple grey white-right"
        "white dark-blue dark-blue white-right";
}

@media (max-width: 48rem) {
    .grid-container {
        width: 100%;
        grid-template-columns: 1fr;
        grid-template-areas: none;
    }

    .purple,
    .grey,
    .white,
    .dark-blue,
    .white-right {
        grid-area: auto;
    }
}
```

Used Flexbox inside each testimonial card to align the profile information and stack the content with consistent spacing:

```css
.card {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}
```

Learned how `minmax(0, 1fr)` creates more resilient Grid columns by allowing them to shrink without causing unwanted overflow:

```css
.grid-container {
    grid-template-columns: repeat(4, minmax(0, 1fr));
}
```

Also practiced combining Grid for page layout and Flexbox for component layout, making the code easier to organize and maintain.

### Continued development

* Continue building more complex layouts using CSS Grid until it becomes second nature.
* Improve accessibility by considering keyboard navigation and semantic HTML in future projects.
* Start incorporating JavaScript into Frontend Mentor challenges to build interactive components.
* Build larger projects that combine responsive layouts with dynamic functionality.

## Author

* Frontend Mentor - [@bangarukondabollapally](https://www.frontendmentor.io/profile/bangarukondabollapally)
* GitHub - [@bangarukondabollapally](https://github.com/bangarukondabollapally)
