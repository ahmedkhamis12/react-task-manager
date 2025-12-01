# React Task Manager

A simple yet powerful task management application built with React. This project demonstrates fundamental React concepts including state management, component composition, and local storage integration.

## Features

- ✅ **Create Tasks** - Add new tasks with ease
- ✅ **Complete Tasks** - Mark tasks as completed or incomplete
- ✅ **Delete Tasks** - Remove tasks individually
- ✅ **Filter Tasks** - View all, active, or completed tasks
- ✅ **Persistent Storage** - Tasks are automatically saved to local storage
- ✅ **Clear Completed** - Remove all completed tasks at once
- ✅ **Responsive Design** - Works seamlessly on different screen sizes

## Project Structure

```
react-task-manager/
├── public/
│   ├── index.html          # Main HTML file
│   ├── manifest.json       # PWA manifest
│   └── robots.txt          # SEO robots file
├── src/
│   ├── components/
│   │   ├── TaskForm.js     # Form component for adding tasks
│   │   ├── TaskItem.js     # Individual task item component
│   │   └── TaskList.js     # List of tasks component
│   ├── App.js              # Main App component
│   ├── App.css             # App styling
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles
│   ├── setupTests.js       # Test configuration
│   ├── reportWebVitals.js  # Performance metrics
│   └── App.test.js         # App component tests
├── package.json            # Project dependencies and scripts
└── README.md               # This file
```

## Technologies Used

- **React** (v19.2.0) - UI library
- **React DOM** (v19.2.0) - React renderer
- **React Scripts** (v5.0.1) - Build tools
- **Local Storage API** - Data persistence
- **CSS** - Styling

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository or navigate to the project directory:
```bash
cd react-task-manager
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The application will open in your browser at `http://localhost:3000`

## Available Scripts

### `npm start`
Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in the browser. The page will reload when you make changes.

### `npm test`
Launches the test runner in interactive watch mode.

### `npm run build`
Builds the app for production to the `build` folder. The build is minified and optimized for the best performance.

### `npm run eject`
**Note: this is a one-way operation. Once you eject, you can't go back!**

## How to Use

1. **Add a Task**: Type a task title in the input field and press Enter or click the "Add Task" button
2. **Complete a Task**: Click the checkbox next to a task to mark it as completed
3. **Delete a Task**: Click the delete button to remove a task
4. **Filter Tasks**: Use the filter buttons to view:
   - **All** - Show all tasks
   - **Active** - Show only incomplete tasks
   - **Completed** - Show only completed tasks
5. **Clear Completed**: Click the "Clear Completed" button to remove all finished tasks

## Component Overview

### App.js
The main component that manages:
- Global task state
- Task CRUD operations (Create, Read, Update, Delete)
- Task filtering logic
- Local storage synchronization

### TaskForm.js
Handles task input and submission functionality

### TaskList.js
Displays filtered tasks and provides filtering controls

### TaskItem.js
Renders individual task items with toggle and delete options

## Data Structure

Each task object contains:
```javascript
{
  id: number,              // Unique identifier (timestamp)
  title: string,           // Task title
  completed: boolean,      // Completion status
  createdAt: ISO string   // Creation timestamp
}
```

## Local Storage

Tasks are automatically persisted to browser's local storage under the key `"tasks"`. The data is:
- Saved after every task modification
- Loaded automatically when the app starts
- Cleared only when explicitly deleted by the user

## Browser Support

This application works on all modern browsers that support:
- ES6 JavaScript
- Local Storage API
- React 19

## Future Enhancements

- 📝 Edit existing tasks
- 🏷️ Add categories/tags to tasks
- 🔔 Task reminders/notifications
- 📊 Task statistics and analytics
- 🎨 Theme customization
- ☁️ Backend integration for cloud sync

## Testing

Run the test suite with:
```bash
npm test
```

Tests are located in files ending with `.test.js` and use Jest and React Testing Library.

## Performance

The application uses React's optimization techniques:
- State management with `useState`
- Effect handling with `useEffect`
- Efficient re-rendering of list items

## Contributing

Contributions are welcome! Feel free to submit issues and enhancement requests.

## License

This project is open source and available under the MIT License.

## Author

Created as a React learning project demonstrating core concepts and best practices.

---

**Last Updated**: December 2, 2025
