# Markdown Viewer

This is a simple, single-file web application that renders Markdown content from an `input.md` file into HTML using Marked.js and styled with Tailwind CSS.

## Features

*   **Markdown to HTML Conversion:** Automatically fetches `input.md` and converts its content to styled HTML.
*   **Responsive Design:** Uses Tailwind CSS for a clean and responsive layout that adapts to different screen sizes.
*   **Single File:** All necessary HTML, CSS (via CDN), and JavaScript (via CDN) are contained within `index.html`.

## Usage

1.  Place the `index.html` file in a directory.
2.  Ensure your Markdown content is saved as `input.md` in the **same directory** as `index.html`.
3.  Open `index.html` in your web browser.

The application will automatically load `input.md`, convert it to HTML, and display it.

## Technologies Used

*   [Marked.js](https://marked.js.org/): A markdown parser and compiler.
*   [Tailwind CSS](https://tailwindcss.com/): A utility-first CSS framework for rapid UI development.

## Project Structure

```
.
├── index.html
├── input.md
└── README.md
└── LICENSE
```

## License

This project is open source and available under the [MIT License](LICENSE).