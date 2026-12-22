# LexiCore

LexiCore is a browser-based German vocabulary study app built with plain HTML, CSS, and JavaScript.

## Project files

- `index.html` is the GitHub Pages entry file.
- `style.css` contains the app styling.
- `app.js` contains the quiz, word library, and theme logic.

## GitHub Pages

This repository is a static site. GitHub Pages should publish it from:

- Branch: `main`
- Folder: `/` (root)

When GitHub Pages is enabled, the site should be available at:

https://jadenbrown-web.github.io/lexicore/

## Interface

The compact, fixed-viewport workspace includes a study dashboard, word library, appearance settings,
quiz, and results. Controls and menus use HTML, CSS, and JavaScript with no GUI framework.
The interface uses SVG icons, CodeStep-style neutral surfaces, blue actions, and small category accents, and pagination for the word library instead of scrolling. Light, dark, and system themes are supported. Existing word and theme storage keys are
preserved so the redesign retains saved vocabulary and preferences.

To preview locally, serve this directory with any static HTTP server. No build step is required.
