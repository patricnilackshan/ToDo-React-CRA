<div align="center">

# ToDo Create React App

A to-do list app built with React (Create React App) featuring search, inline editing and `localStorage` persistence.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Create React App](https://img.shields.io/badge/Create_React_App-09D3AC?style=flat-square&logo=createreactapp&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal learning project bootstrapped with [Create React App](https://github.com/facebook/create-react-app). The app keeps its list in React state with `useState`, splits the UI into small function components (header, add form, search, list, footer), and writes every change to the browser's `localStorage` under the `todo_list` key.

## Features

- Add new to-do items
- Mark items as done with a checkbox (completed items are struck through)
- Edit an item's text inline
- Delete items
- Live search that filters the list as you type
- Footer showing the total item count
- Persistence across reloads via `localStorage`

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | React 18, JavaScript |
| Tooling | Create React App (`react-scripts` 5) |
| Icons | react-icons (Font Awesome set) |
| Testing | Jest, React Testing Library |

## Getting Started

### Prerequisites
- Node.js 16+ and npm

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/ToDo-Create-React-App.git
cd ToDo-Create-React-App
npm install
npm install react-icons   # used by src/Content.js but not yet listed in package.json
npm start                 # dev server at http://localhost:3000
```

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Runs the app in development mode at [http://localhost:3000](http://localhost:3000) with hot reload |
| `npm test` | Launches the test runner in interactive watch mode |
| `npm run build` | Builds an optimized, minified production bundle into `build/` |
| `npm run eject` | Copies the CRA build configuration into the project (one-way operation) |

See the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started) for more details.

## Project Structure

```
ToDo-Create-React-App/
├── public/              # index.html, icons, manifest
├── src/
│   ├── App.js           # state, localStorage persistence, add/edit/check/delete handlers
│   ├── Header.js        # page header
│   ├── AddItem.js       # new-item form
│   ├── Search.js        # search box
│   ├── Content.js       # list rendering with check, edit and delete controls
│   ├── Footer.js        # item count
│   └── index.js         # entry point
└── package.json
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
