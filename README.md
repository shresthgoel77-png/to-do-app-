# 📝 To-Do App (HTML, CSS, JavaScript)

A simple and interactive To-Do application built using **HTML**, **CSS**, and **Vanilla JavaScript**. This project helps users manage daily tasks efficiently with a clean UI and basic functionality like adding, deleting, and marking tasks as complete.

---

## 🚀 Features

* ✅ Add new tasks
* ✏️ Edit existing tasks *(optional if implemented)*
* ✔️ Mark tasks as completed
* 🗑️ Delete tasks
* 💾 Data persistence using `localStorage` *(if implemented)*
* 📱 Responsive design for mobile and desktop
* 🎨 Clean and minimal UI

---

## 📂 Project Structure

```
todo-app/
│
├── index.html       # Main HTML file
├── style.css        # Styling for the app
├── script.js        # JavaScript logic
└── README.md        # Project documentation
```

---

## 🛠️ Technologies Used

* **HTML5** – Structure of the app
* **CSS3** – Styling and layout (Flexbox/Grid)
* **JavaScript (ES6)** – Functionality and interactivity
* **LocalStorage API** – For saving tasks (optional)

---

## 📸 Screenshots

*(Add screenshots here if available)*

---

## ⚙️ Installation & Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/todo-app.git
   ```

2. Navigate to the project folder:

   ```bash
   cd todo-app
   ```

3. Open `index.html` in your browser:

   * Double-click the file
     OR
   * Use Live Server (VS Code extension)

---

## 💡 How It Works

* Users can input a task and click the **Add** button.
* The task is dynamically added to the DOM using JavaScript.
* Tasks can be:

  * Marked as completed (toggle class)
  * Removed from the list
* If `localStorage` is used:

  * Tasks are saved in the browser
  * Automatically loaded when the page reloads

---

## 📌 Example Code Snippet

### Adding a Task

```javascript
function addTask(taskText) {
  const li = document.createElement("li");
  li.textContent = taskText;

  const deleteBtn = document.createElement("button");
  deleteBtn.textContent = "Delete";

  deleteBtn.onclick = () => li.remove();

  li.appendChild(deleteBtn);
  document.querySelector("#taskList").appendChild(li);
}
```

---

## 🧪 Future Improvements

* 🔍 Search and filter tasks
* 📅 Add due dates and reminders
* 🌙 Dark mode toggle
* ☁️ Backend integration (Node.js / Firebase)
* 🧑‍🤝‍🧑 User authentication

---

## 🐞 Known Issues

* Tasks may not persist without `localStorage`
* No validation for empty input
* UI may need improvements on very small screens

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch (`feature/your-feature-name`)
3. Commit your changes
4. Push to your fork
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 🙌 Acknowledgements

* Inspired by beginner-friendly JavaScript projects
* Great for learning DOM manipulation and event handling

---

## 📬 Contact

If you have any suggestions or feedback, feel free to reach out:

* GitHub: https://github.com/your-username

---

⭐ If you like this project, consider giving it a star!
