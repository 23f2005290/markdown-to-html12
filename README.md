# Markdown to HTML Viewer

This is a simple, single-page web application designed to render Markdown files (`input.md`) into clean, responsive HTML using a combination of JavaScript, `marked.js`, and Tailwind CSS.

## Features

*   **Markdown to HTML Conversion:** Utilizes `marked.js` to parse and convert Markdown syntax into semantic HTML.
*   **Responsive Design:** Built with Tailwind CSS, ensuring a great viewing experience across various devices and screen sizes.
*   **Clean User Interface:** A minimalist and modern design.
*   **Dark Mode Support:** Automatically adjusts to the user's system preference for light or dark mode.
*   **Self-contained:** All necessary scripts and styles are embedded or linked via CDN for ease of deployment.

## Usage

To use this application:

1.  Ensure you have an `input.md` file in the same directory as `index.html`.
2.  Open `index.html` in your web browser.

The application will automatically fetch `input.md`, convert its content to HTML, and display it within the page.

## Technologies Used

*   **HTML5:** For the page structure.
*   **Tailwind CSS:** For styling and responsive design (via CDN with Typography plugin).
*   **Marked.js:** For efficient Markdown parsing and conversion (via CDN).
*   **JavaScript (ES6+):** For fetching the Markdown file and handling the rendering logic.
