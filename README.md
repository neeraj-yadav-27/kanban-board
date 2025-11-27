# 📌 Basic Kanban Board

A simple Kanban Board built using **HTML**, **CSS**, and **JavaScript**, supporting drag-and-drop tasks, task persistence using LocalStorage, and live category counts.

This project provides a minimal, clean interface similar to modern kanban tools.

## 🎯 Features

- **Three Boards:** Enjoy the game on any modern browser.
  - 📝 To Do
  - 🚧 In Progress
  - ✅ Done
- **Add New Task** (Added automatically to To-Do column)

- **Drag & Drop Tasks** between columns.
- **Delete Tasks**
- **Save tasks in LocalStorage** (auto-save after every change)
- **Retrieve tasks on page load**
- **Live count of tasks** shown on each column

## 🖼 UI Preview

The layout is inspired by this design:

![Kanban Board](kanban_board.png)

## 📂 Project Structure

```bash
/kanban-board
│── index.html
│── style.css
│── script.js
│── README.md
│── kanban_board.png
```

## 🚀 Getting Started

To view and run this project locally, follow these simple steps:

#### Prerequisites

You only need a modern web browser (like Chrome, Firefox, or Edge).

#### Installation

1. **Clone the repository:**

```bash
git clone https://github.com/neeraj-yadav-27/kanban-board.git
```

2. **Navigate to the project directory:**

```bash
cd kanban-board
```

3. **Open the project:**
   Simply open the `index.html` file in your preferred web browser.

## 🧱 Code Overview

### 📌 index.html

Contains the layout of the Kanban board, including the To-Do, In-Progress, and Done columns, and a modal/button to create new tasks.

### 🎨 style.css

Handles the UI styling including:

- Dark UI theme
- Rounded task cards
- Hover effects
- Board layouts

### ⚙️ script.js

Manages all functionality:

- Add task
- Drag/drop movement
- Storing and retrieving tasks
- Updating board counts
- Deleting tasks

## 💾 LocalStorage Format

Tasks are stored in LocalStorage as JSON:

```json
{
  "todo": [
    {
      "title": "Register",
      "description": "Create register page with React"
    }
  ],
  "inprogress": [],
  "done": []
}
```

## 📥 Add New Task

Click the **Add New Task** button → Fill in title & description → Task appears in the **To-Do** board.

## 🔁 Drag & Drop

You can drag and drop tasks between columns:

- To-Do → In Progress

- In Progress → Done

- Backwards as well

The state is updated instantly in LocalStorage.

## ❌ Delete Task

Each task contains a delete button to remove it permanently.

## 📊 Task Count

Each board shows a live count:
Example:

```scss
To Do (2)
In Progress (1)
Done (3)
```

The count updates automatically when:

- You add a task
- Delete a task
- Drag a task between boards

## 🔧 Future Improvements (optional ideas)

- Add editing of tasks
- Add drag-handle icon
- Add dark/light toggle
- Add animations while dragging
- Add tags / priority colors

## 📝 License

This project is open-source and free to use.
