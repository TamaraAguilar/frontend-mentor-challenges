# Frontend Mentor - Recipe page solution

This is a solution to
the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).
Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
    - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![img_1.png](img_1.png)

Desktop View

![img_2.png](img_2.png)

Mobile view

### Links

- Solution
  URL: [Add solution URL here](https://github.com/TamaraAguilar/frontend-mentor-challenges/tree/main/recipe-page-main)
- Live Site URL: [Add live site URL here](https://tamaraaguilar.github.io/frontend-mentor-challenges/recipe-page-main/)

## My process

### Built with

- Semantic HTML5 markup
- Mobile-first workflow
- [Tailwind](https://tailwindcss.com/) - For styles
- Tailwind `@theme` for custom colors and fonts

### What I learned

With this exercise, I learned about mobile-first approach, for example:

```html
<main class="recipe mx-8 p-0 sm:mx-auto sm:p-8 sm:bg-white sm:w-3xl sm:my-12 sm:rounded-2xl">
```

In this example, the classes without a prefix apply at every screen size, and then the ones that start with `sm:`
take over from 640px and wider. I was surprised by how easy it was to shift to desktop mode once I had the mobile
design down.

I also learned to use Tailwind to style the bullets or numbers within a list, for example:

```html
<li class="instructions-list-item py-2 marker:text-brown-800 marker:font-bold pl-4">
```

In this example, the `marker:` prefix allowed me to apply specific styles to the numbers on a list, such as the color
and font weight.

Finally, I practiced using semantic HTML, wrapping the whole recipe in an `<article>` inside `<main>` and splitting
it into `<section>` elements, so the page makes sense to screen readers and not just visually.

### Useful resources

- [Tailwind Documentation](https://tailwindcss.com/docs/responsive-design) - This helped me look for specific styles or
  configurations that I wanted to apply.
- [MDN: The Article element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/article) and
  [MDN: The Section element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/section) - These
  helped me understand when to use each one.

### AI Collaboration

All the code was written by hand, and I used Claude to give me tips on how to use more semantic HTML, and also when I
needed specific Tailwind classes that I did not know how to apply.

## Author

- Frontend Mentor - [@TamaraAguilar](https://www.frontendmentor.io/profile/TamaraAguilar)