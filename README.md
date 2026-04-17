# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./images/desktop-preview.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/jabssdev/four-card-feature-section)
- Live Site URL: [GitHub Pages](https://jabssdev.github.io/four-card-feature-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- BEM Methodology
- Accessibility (A11y) Best Practices

### What I learned

In this project, I reinforced my knowledge of responsive design and web accessibility. Some key points:

#### 1. CSS Grid & Flexbox for Complex Layouts

I learned to combine both systems to achieve the staggered layout. I used **CSS Grid** for the main 3-column structure and **Flexbox** for the center column and the total centering of the page.

```css
/* Estructura principal en Desktop */
@media (min-width: 1024px) {
	.features {
		grid-template-columns: repeat(3, 1fr);
		align-items: center; /* Alineación vertical central para las tarjetas laterales */
		gap: 3rem;
	}
}
```

#### 2. Advanced Accessibility

I implemented `aria-labelledby` in the `<article>` tags to improve the experience of users who use screen readers, giving them clear context for each section. Additionally, I added `:focus-visible` styles and support for `prefers-reduced-motion`.

```html
<article class="card card--cyan" aria-labelledby="card-supervisor">
	<h2 class="card__title" id="card-supervisor">Supervisor</h2>
	...
</article>
```

#### 3. Modern Units and SEO

I used `dvh` (Dynamic Viewport Height) for better behavior in mobile browsers and added **Open Graph** metadata to optimize SEO and appearance when sharing the project on social networks.

## Author

- Frontend Mentor - [@jabssdev](https://www.frontendmentor.io/profile/jabssdev)
- GitHub - [JabssDev](https://github.com/jabssdev)
