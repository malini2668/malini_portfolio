# S. Jeyamalini — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS, and vanilla JavaScript.

## Project files

All files are kept directly in the project root. There are no `images`, `assets`, or other subfolders.

- `index.html` — portfolio content and page structure
- `style.css` — responsive styling
- `main.js` — mobile navigation and footer year
- `profile.webp` — supplied profile photo
- `resume.pdf` — supplied resume PDF

## Run locally

1. Extract the ZIP file.
2. Open the `portfolio` folder.
3. Double-click `index.html`, or open the folder in VS Code and use a local static server.

No build step or package installation is required.

## Resume

Both resume buttons link to `./resume.pdf` and use the browser's download attribute. Keep `resume.pdf` in the same folder as `index.html`.

## Deployment

For Vercel, import this folder as a static project. Set the project root to this folder and leave the framework preset as **Other**. No build command or output directory is required. The deployed resume should be available at `/resume.pdf`.
