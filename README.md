## Table of contents

- [Links](#links)
- [Built with](#built-with)
- [What I learned](#what-i-learned)
- [Continued development](#continued-development)
- [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

### Links

- Solution URL: https://github.com/shadymo2291/Stats_preview_card_component_solution

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- pseudo-element

### What I learned

In this project, I used some CSS properties to help with responsive font size, such as @media, also I learned how to use pseudo-elements, transition, and animation

To see how you can add code snippets, see below:
.container .card .image {
position: relative;
}
.container .card .image::before {
content: "";
width: 100%;
height: 100%;
border-radius: 0 var(--p_border-reduis) var(--p_border-reduis) 0;
background-color: #7c00c977;
position: absolute;
}

### Continued development

I want to learn more about responsive websites and how to use pseudo-elements.

### Useful resources

- [w3schools] https://www.w3schools.com/css/css_pseudo_elements.asp

## Author

- Frontend Mentor - [@shadymo2291](https://www.frontendmentor.io/profile/shadymo2291)

## Acknowledgments

I want to thank everyone who helped me to learn and to code, especially the Elzero Web School channel on YouTube
