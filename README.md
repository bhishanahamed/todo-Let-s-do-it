# Let's do it! - A Dynamic To-Do List WebApp

A modern, aesthetic, and fully functional to-do list web application built with HTML, CSS, and JavaScript. Stay organized and manage your tasks with ease using this dynamic task management tool.

## Features

✨ **Core Functionality**
- ➕ Add new tasks easily with a simple input form
- ✅ Mark tasks as complete with visual feedback
- ❌ Delete tasks you no longer need
- ✏️ Edit task descriptions
- 💾 Persistent storage using browser localStorage

🎨 **Theme Support**
- 🌑 **Standard Theme** - Dark gradient background with warm text
- ☀️ **Light Theme** - Bright, clean white and blue gradient
- 🌙 **Darker Theme** - Ultra-dark for low-light environments
- Theme preference is saved and persists across sessions

⏰ **Additional Features**
- Real-time date and time display
- Responsive and mobile-friendly design
- Clean, intuitive user interface
- Font Awesome icons for better visual clarity

## Technologies Used

- **HTML5** - Semantic markup and structure
- **CSS3** - Styling with flexbox and gradients
- **JavaScript (ES6)** - Dynamic functionality and DOM manipulation
- **Font Awesome** - Icon library for UI elements
- **Google Fonts** - Work Sans font family
- **Browser localStorage** - Client-side persistent data storage

## Project Structure

```
todo-list/
├── index.html          # Main HTML file
├── CSS/
│   └── main.css        # Styling and theme definitions
├── JS/
│   ├── main.js         # Core functionality and task management
│   └── time.js         # Date and time display
└── README.md           # This file
```

## Getting Started

### Installation

1. Clone or download this project to your local machine
2. Navigate to the project directory:
   ```bash
   cd todo-list
   ```
3. Open `index.html` in your web browser

That's it! No build process or dependencies required.

## How to Use

1. **Add a Task**
   - Type your task in the input field
   - Click the "I Got This!" button or press Enter
   - Your task will appear in the list below

2. **Manage Tasks**
   - **✅ Check** - Mark a task as complete (strikethrough effect)
   - **✏️ Edit** - Modify the task description
   - **❌ Delete** - Remove a task from your list

3. **Change Theme**
   - Click on the colored circles at the top of the page
   - Your theme preference is automatically saved

4. **View Date & Time**
   - Current date and time is displayed at the top of the page

## Features in Detail

### Local Storage
All your tasks are automatically saved in your browser's localStorage, so they persist even after you close the browser or restart your computer.

### Theme Persistence
Your selected theme is remembered and applied automatically the next time you visit the app.

### Input Validation
The app includes validation to prevent adding empty tasks - it will alert you if you try to submit an empty task.

## Browser Compatibility

This application works on all modern browsers that support:
- HTML5
- CSS3 (Flexbox)
- ES6 JavaScript
- localStorage API

## Future Enhancements

Potential features for future updates:
- Task categories or tags
- Filtering and sorting options
- Due dates and reminders
- Task priority levels
- Dark mode toggle
- Export/Import tasks

## License

This project is open source and available for personal and educational use.

## Author

Created as a dynamic and aesthetic task management solution.

---

**Happy task managing! Let's do it! 💪**
