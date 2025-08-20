# Frontend Mentor - FAQ Accordion Solution

This is a solution to the [FAQ accordion challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/faq-accordion-wyfFdeBwBz). This challenge helped reinforce responsive layout techniques, accessible components, and dynamic content toggling using vanilla JavaScript.

## Table of Contents

* [Overview](#overview)

  * [The Challenge](#the-challenge)
  * [Screenshot](#screenshot)
  * [Links](#links)
* [Built With](#built-with)
* [What I Learned](#what-i-learned)
* [Continued Development](#continued-development)
* [Author](#author)

---

## Overview

### The Challenge

Users should be able to:

* Toggle the visibility of answers when clicking on a question
* See different icons for expanded/collapsed states
* Navigate and interact using only the keyboard
* View the layout properly on mobile and desktop
* See focus and hover styles for interactivity

### Screenshot

![FAQ Accordion Screenshot](./assets/images/_C__Users_hp_Documents_Wifey_PORTFOLIO_Frontend-Mentor_faq-accordion-main_index.html.png)

### Links

* **Solution URL**: [Frontend Mentor](https://www.frontendmentor.io/solutions/faq-accordion-accessible-responsive-accordion-with-vanilla-js-K2jCCt8E_W)
* **Live Site URL**: [Live Site](https://cozyamy.github.io/faq-accordion-main/)

---

## Built With

* Semantic **HTML5**
* **CSS custom properties** for theme and spacing
* **Flexbox** for layout alignment
* **Responsive design** with media queries
* **Accessible JavaScript accordion** logic using:

  * `aria-expanded`
  * `hidden` attribute
  * Keyboard interactivity

---

## What I Learned

* How to implement accessible and semantic accordions with `aria-*` attributes
* How to switch icons dynamically based on open/closed state
* How to ensure expanding accordion content pushes layout **down** (instead of overlaying or shifting awkwardly)
* How to set up responsive background images with `::before` and `z-index`

```css
body::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 148px;
  background-image: url('./assets/images/background-pattern-desktop.svg');
  background-repeat: no-repeat;
  background-size: cover;
  z-index: -1;
}
```

---

## Continued Development

In future components, I’d like to explore:

* Smoother open/close animations for the accordion
* Using `requestAnimationFrame()` for performant JavaScript animations
* Improving keyboard navigation using arrow key controls

---

## Author
- Website - [Amarachi Iheakam-Edmund](https://amietech.com/)
- Frontend Mentor - [@Cozyamy](https://www.frontendmentor.io/profile/Cozyamy)
- Twitter - [@AmyyCozy](https://www.twitter.com/AmyyCozy)