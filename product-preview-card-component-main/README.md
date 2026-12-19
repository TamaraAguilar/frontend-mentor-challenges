# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![img.png](img.png)

*Desktop View*

![img_1.png](img_1.png)

### Links

- Solution URL: [View repo](https://github.com/TamaraAguilar/frontend-mentor-challenges/tree/main/product-preview-card-component-main)
- Live Site URL: [View live site](https://tamaraaguilar.github.io/frontend-mentor-challenges/product-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- Mobile-first workflow
- [Tailwind](https://tailwindcss.com/) - For styles

### What I learned

In this exercise, I learned how to use flex to arrange elements within my page: `flex-col` to stack them on mobile, and a row layout on desktop. For example:

```html
<body class="bg-cream font-montserrat min-h-screen text-grey flex flex-col">
```

I also used `flex-1` to make the main section expand through most of the page, which leaves the footer at the bottom:

```html
<main class="flex-1 flex items-center justify-center">
```

Finally, I used a new HTML tag, `<s>`, for the old price. It marks content that is no longer accurate, and browsers draw the line through it by default:

```html
<s class="pl-4">$169.99</s>
```

### Continued development

I want to keep practicing Flexbox and Tailwind's responsive breakpoints, and also learn how to build more complex layouts with CSS Grid.

As a reminder to myself, these are the steps to set up Tailwind in a plain HTML project:

1. Install Tailwind:

```bash
npm install tailwindcss @tailwindcss/cli
```

2. Create an `input.css` file and add:

```css
@import "tailwindcss";
```

3. Link the compiled CSS in `index.html`:

```html
<link href="./output.css" rel="stylesheet" />
```

4. Start the build process:

```bash
npx @tailwindcss/cli -i ./input.css -o ./output.css --watch
```

### AI Collaboration

All the code is handwritten and tested through trial and error with Tailwind classes. I used Claude as a chatbot mainly to ask questions about certain Tailwind classes, which I then tested myself, and also to get tips on my semantic HTML.

## Author

- Frontend Mentor - [@TamaraAguilar](https://www.frontendmentor.io/profile/TamaraAguilar)
