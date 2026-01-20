# paste-app

A lightweight paste-sharing React app built with Vite. Provides quick creation, listing, and viewing of text pastes.

## Features
- Create and view pastes
- Client-side state management with Redux
- Simple, responsive UI

## Tech stack
- Vite + React ([index.html](index.html), [src/main.jsx](src/main.jsx))
- Components: [`App`](src/App.jsx), [`Home`](src/components/Home.jsx), [`Navbar`](src/components/Navbar.jsx), [`Paste`](src/components/Paste.jsx), [`ViewPaste`](src/components/ViewPaste.jsx)
- Redux: [`pasteSlice`](src/redux/pasteSlice.js), [`store`](src/redux/store.js)
- Utilities: [`formatDate`](src/utlis/formatDate.js)
- Static data: [src/data/Navbar.js](src/data/Navbar.js)
- Styling: [src/App.css](src/App.css), [src/index.css](src/index.css)

## Repository structure
- [index.html](index.html)
- [package.json](package.json)
- [vite.config.js](vite.config.js)
- public/
- src/
  - [main.jsx](src/main.jsx)
  - [App.jsx](src/App.jsx)
  - [components/](src/components/)
    - [Home.jsx](src/components/Home.jsx)
    - [Navbar.jsx](src/components/Navbar.jsx)
    - [Paste.jsx](src/components/Paste.jsx)
    - [ViewPaste.jsx](src/components/ViewPaste.jsx)
  - [redux/](src/redux/)
    - [pasteSlice.js](src/redux/pasteSlice.js)
    - [store.js](src/redux/store.js)
  - [utlis/formatDate.js](src/utlis/formatDate.js)
  - [data/Navbar.js](src/data/Navbar.js)
- .gitignore
- README.md (this file)

## Quickstart

1. Install dependencies
```sh
npm install
npm run dev
```
gh repo create YOUR_USERNAME/Pasteratops --public --source=. --remote=origin --push