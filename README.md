<!-- README for form-creator: shown on the repo's GitHub page -->
# Form Creator

A React app for building simple forms. Add fields from the sidebar, type into them, and see the generated form update live in the preview panel next to it.

> 🚧 **Work in progress** – an early-stage personal project (2024) for practising React state and component communication.

## Features

- **Add fields:** click **Add Field** in the sidebar to create a new input
- **Live preview:** whatever you type appears straight away in the output form
- **Sidebar layout:** styled with Bootstrap and Bootstrap Icons

## How it works

`SideBar` keeps the list of fields in React state and sends every change up to `App` through a callback. `App` passes that data down to `OutputForm`, which renders the preview. This is the standard React pattern of *lifting state up* so two sibling components can share data.

```
SideBar  ──onFormChange──►  App (state)  ──formData──►  OutputForm
```

## Tech stack

React 18 · Create React App · React Bootstrap · Bootstrap 5 · Bootstrap Icons

## Run locally

You need [Node.js](https://nodejs.org/).

```bash
# Get the code and install packages
git clone https://github.com/alaricXshiran/form-creator.git
cd form-creator
npm install

# Start the app on http://localhost:3000
npm start
```

## Planned

- Choose field types (text, email, number, dropdown, checkbox)
- Edit field labels and remove fields
- Export the finished form as HTML or JSON
