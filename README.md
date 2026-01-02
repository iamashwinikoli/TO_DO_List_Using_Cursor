# To-Do List React Application

A beautiful, modern to-do list application built with React. Features include adding, editing, completing, and deleting tasks, with filtering options and localStorage persistence.

## Features

- ✅ Add new tasks
- ✅ Mark tasks as complete/incomplete
- ✅ Edit existing tasks
- ✅ Delete tasks
- ✅ Filter tasks (All, Active, Completed)
- ✅ Clear all completed tasks
- ✅ Persist data in localStorage
- ✅ Responsive design
- ✅ Beautiful, modern UI

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5173`)

### Build for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

To preview the production build locally:

```bash
npm run preview
```

## Technologies Used

- React 18
- Vite (build tool)
- CSS3 (for styling)

## Project Structure

```
TO-DO-List/
├── src/
│   ├── App.jsx          # Main application component
│   ├── App.css          # Application styles
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
└── README.md            # This file
```

## Usage

1. **Add a task**: Type in the input field and click "Add" or press Enter
2. **Complete a task**: Click the checkbox next to a task
3. **Edit a task**: Click the edit icon (✏️) or click on the task text (only for active tasks)
4. **Delete a task**: Click the delete icon (🗑️)
5. **Filter tasks**: Use the filter buttons (All, Active, Completed)
6. **Clear completed**: Click the "Clear Completed" button at the bottom

Your tasks are automatically saved to localStorage and will persist between page reloads.

## License

MIT

