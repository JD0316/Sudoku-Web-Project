# Sudoku Master - Mock Website

This project is a mock website for the popular puzzle game, Sudoku. It was created as an academic assignment to demonstrate proficiency in pure HTML and CSS. The website is currently non-interactive and serves as a wireframe foundation for future development. All pages are designed to be responsive and mobile-friendly.

---

## Project Information

*   **Live Website URL:** https://jd0316.github.io/Sudoku-Web-Project/
*   **GitHub Repo:** https://github.com/JD0316/Sudoku-Web-Project.git
*   **Video Walkthrough:** https://youtu.be/Iikt-GwyYCs
*   **Collaborators:** N/A

---

## Writeup

### What was the most challenging piece of this assignment?

The most challenging aspect of this assignment was implementing complex, grid-based layouts and ensuring they were fully responsive without the aid of any CSS frameworks like Bootstrap or JavaScript. Crafting the 9x9 and 6x6 Sudoku grids using only CSS Grid, especially managing the distinct borders for the sub-grids, required careful planning and precise use of pseudo-classes like `:nth-child`. It was a valuable, hands-on experience that solidified my understanding of modern CSS layout techniques. Overall, the assignment took approximately 6 hours to complete, from initial setup to final styling.

### What decisions did you make when you made your site mobile friendly?

To ensure the site was mobile-friendly, I adopted a "mobile-first" mindset where possible. The primary decisions revolved around the navigation bar and content scaling. For the navbar, I used a `@media` query to transform it from a horizontal layout on desktops to a vertical, stacked layout on screens narrower than 768px, making the links easy to tap. For content like the Sudoku grids, I switched from fixed pixel widths to viewport units (`vw`), allowing the grids to fluidly resize with the screen. Similarly, images and form containers were given a `width` of `100%` and a `max-width` to prevent them from overflowing on small screens while maintaining a reasonable size on larger displays.

### What did you take into account when you developed the design of your website?

When developing the design, the main goal was to create a clean, modern, and intuitive user interface. I chose a simple and professional color palette, with a dark blue (`#2c3e50`) for the navigation bar to create strong contrast and a clear visual hierarchy. For typography, I selected the `Segoe UI` font family because it is highly readable on screens. I am particularly proud of the consistent use of spacing (`padding` and `margin`) and subtle transitions on interactive elements like links and buttons, which gives the site a polished feel and provides clear feedback to the user without relying on JavaScript.

### Given more time or resources, what additional features would you add to your site in the future?

Given more time, the most obvious next step would be to bring the site to life with JavaScript. I would implement the core game logic, including a functional timer, input validation to prevent incorrect moves (e.g., duplicate numbers in a row), and a "check puzzle" feature. Beyond that, I would add a backend component with a database to support user registration, login, and the ability to save game progress and track high scores permanently. Finally, adding different themes (like a dark mode) and more puzzle difficulties would greatly enhance the user experience.

### How many hours did you spend on this assignment?

6 hours

---

## Assumptions & Attributions

*   **Assumptions:** It was assumed that a clean, professional, and minimalist design would be appropriate for this project, as no specific design mockups were provided. The folder structure was created based on best practices for organizing web projects, with common assets separated from page-specific ones.
*   **Attributions:** No external CSS or JavaScript libraries were used in this project. The font `Segoe UI` is a standard system font. 