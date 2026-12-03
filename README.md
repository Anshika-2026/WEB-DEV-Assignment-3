# Responsive Full Stack Developer Portfolio - Anshika Tyagi

A modern, responsive personal portfolio website built with HTML5 and CSS Grid, featuring a cobalt blue (`#0047ab`) and coral orange (`#ff7043`) theme on a light gray (`#f0efef`) background with `Poppins` typography.

## Sections Implemented

* **Sticky Navigation Header:** Uses a two-column grid layout with the site title ("My Portfolio") on the left and horizontal navigation links (**About**, **Skills**, **Projects**, **Contact**) on the right with smooth anchor scrolling.
* **Hero Section (`#whole`):** Features a bold headline ("Hi, I am Full Stack Developer") with coral orange text highlighting, a brief stack overview, and a circular profile avatar (`265px × 265px`) with a white border.
* **About Me Section:** Introduces Anshika Tyagi, her B.Tech studies at KRMU, and her goals in web development.
* **My Skills Section (`.skills`):** Displays three distinct cobalt blue skill cards (**HTML**, **CSS**, **JavaScript**) with proficiency levels arranged in a 3-column grid.
* **My Projects Section (`.projects`):** Showcases featured web development projects (**Project 1** and **Project 2**) inside centered white cards with subtle borders.
* **Contact Me Section (`.contacts`):** A centered, compact contact card with styled inputs for Name, Email, Message, and a cobalt blue **SEND** button with hover effects.
* **Footer:** A full-width cobalt blue footer bar at the bottom of the page.

## Layout Techniques & Breakpoints Used

* **Main Layout Techniques:**
  * **CSS Grid Layout:** Used throughout the page structure—including `grid-template-columns: 1fr auto` for the sticky header and hero banner, `grid-auto-flow: column` for navigation items, and `repeat(3, 1fr)` for the 3-column skills grid.
  * **CSS Positioning & Smooth Scroll:** Implements `position: sticky` on the `<header>` and `scroll-behavior: smooth` on `<html>` for seamless navigation.
  * **Box Model & Visual Polish:** Uses `box-sizing: border-box`, `border-radius: 50%` for the circular profile image, and `:hover` transitions on links and buttons.
* **Responsive Breakpoints:**
  * **Desktop (`min-width: 701px`):** Displays the side-by-side header and hero section, `3.2rem` hero heading, `265px` profile image, and a 3-column skills grid.
  * **Mobile & Tablet (`@media (max-width: 700px)`):** Stacks the header, hero section, and skills cards into a single-column (`1fr`) layout, centers text alignment, reduces the hero heading to `2.2rem`, and resizes the profile photo to `200px × 200px`.

## How to Open Locally

1. Download or clone this repository to your computer.
2. Ensure both `index.html` and `style.css` are saved in the same folder.
3. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox), or open the folder in VS Code and run it using **Live Server**.

## Links

* **Live Website:** [View Live Website] https://anshika-2026.github.io/WEB-DEV-Assignment-3/Assignment%203/index.html


