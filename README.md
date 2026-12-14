# Kanban Task Manager

A small Kanban board for managing tasks across three columns: **To Do**, **In Progress** and **Completed**.
Built without a framework, using TypeScript compiled to JavaScript, plain DOM APIs and Tailwind CSS.

**Live demo:** https://islamam112006-hash.github.io/kanpan/

## Features

- Create, edit and delete tasks
- Each task has a title, priority (low, medium, high), due date and description
- Three status columns with a live task counter on each
- Form validation with inline error messages (title and due date)
- Tasks due within two days are highlighted
- Tasks are saved in the browser with `localStorage`, so they stay after a refresh

## Tech

- TypeScript (compiled to JavaScript in `js/`)
- HTML and Tailwind CSS v4
- Font Awesome icons

## Project structure

```
index.html
css/            Tailwind input and generated styles
js/
  main.ts       entry point and shared interfaces
  component/    MainUI, Task, Validator classes
  Enum/         Priority and Status enums
```

## Run it

Open `index.html` in a browser, or use the live demo. To rebuild the CSS after changing styles:

```bash
npm install
npx @tailwindcss/cli -i ./css/input.css -o ./css/style.css --watch
```
