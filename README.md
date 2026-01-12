# 📝 Vue 3 Todo List App

A simple and clean **Todo List application** built with **Vue 3 (Composition API)**. This project focuses on practicing Vue reactivity, computed properties, watchers, and browser localStorage persistence.

---

## ✨ Features

* ➕ Add new tasks
* 🚫 Prevent duplicate tasks (case-insensitive)
* ✅ Mark tasks as done / undone
* 🗑️ Delete individual tasks
* 🧹 Delete all tasks
* 🧹 Delete all completed (done) tasks
* 📊 Live counter for:

  * Total tasks
  * Completed tasks
* 💾 Persistent data using **localStorage**
* 🎨 Simple and responsive UI styled with **Tailwind CSS**

---


## 📸 UI Preview


![Todo List App Screenshot](image.png)


---

## 🛠️ Built With

* **Vue 3** – Composition API
* **Tailwind CSS** – Styling
* **JavaScript (ES6+)**
* **LocalStorage API** – Data persistence

---

## 📂 Project Structure

```bash
src/
├── App.vue
├── main.js
└── assets/
```

> All logic is handled inside a single Vue component using `<script setup>`.

---

## ⚙️ Core Logic Overview

### State Management

* `tasks`: Stores all todo items
* `task`: Model for the input field
* `count`: Total number of tasks

### Computed Properties

* `countDone`: Automatically calculates completed tasks

### Watchers

* Watches the `tasks` array deeply
* Saves updates to **localStorage** automatically

### Lifecycle

* `onMounted`: Loads saved tasks from localStorage on app startup

---

## 🧠 Validation Rules

* Empty tasks cannot be added
* Duplicate tasks are prevented (case-insensitive & trimmed)
* Alerts are shown for invalid actions (e.g., deleting when list is empty)

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/todo-list-vue.git
cd todo-list-vue
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run the Development Server

```bash
npm run dev
```

The app will be available at:

```
http://localhost:5173
```

---

## 📸 UI Preview

The UI includes:

* Gradient background
* Card-based task list
* Rounded buttons and badges
* Clear visual indication for completed tasks

---

## 📌 Learning Goals

This project is ideal for:

* Beginners learning **Vue 3 Composition API**
* Understanding `ref`, `computed`, `watch`, and lifecycle hooks
* Practicing state persistence with `localStorage`
* Structuring clean and readable Vue components

---

## 🧑‍💻 Author

**Mohammad Mashaikh**

---

## 📄 License

This project is open-source and available under the **MIT License**.

---

Feel free to fork, improve, and experiment with this project 🚀
