# B M Sumanth - Personal Portfolio

A handcrafted, premium personal portfolio website designed to tell a story through clean typography, smooth micro-interactions, and a bespoke aesthetic. Built purely with HTML, CSS, and Vanilla JavaScript.

## Features
- **Semantic HTML5:** Clean and accessible structure.
- **CSS Custom Properties:** Seamless switching between Dark (default) and Light themes.
- **IntersectionObserver Animations:** Elements fade and slide smoothly into view upon scrolling.
- **Custom CSS Mockups:** Project displays are coded directly in CSS (terminal, application window, browser window) instead of relying on flat image screenshots.
- **Vanilla JavaScript:** Lightweight functionality without any bloated frameworks.
- **Responsive Design:** Mobile-first layout scaling flawlessly to desktop viewports.

## File Structure
- `index.html` - The main structure of the portfolio.
- `style.css` - All styling, theme variables, layout rules, and animations.
- `script.js` - Logic for theme toggling, scroll observing, and typewriter effect.
- `B M Sumanth.pdf` - (Provide your own resume file in the root directory).

## How to View
Since the project relies solely on static files, you can simply open `index.html` in any modern web browser to view the portfolio.

For the best experience while developing or modifying, use a local development server (like VS Code's "Live Server" extension).

## Customization
- **Colors & Fonts:** Modify the CSS variables inside the `:root`, `[data-theme="dark"]`, and `[data-theme="light"]` selectors in `style.css`.
- **Typing Effect:** Adjust the words array in the `initTypewriter` function within `script.js`.
