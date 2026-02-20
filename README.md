 📝 Task Manager Application

A simple and user-friendly Task Manager application that helps you organize, track, and manage your daily tasks. It supports both a *Command-Line Interface (CLI)* and a *Graphical User Interface (GUI)*.

---

 📋 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

 About the Project

The Task Manager is a beginner-friendly productivity application built with Python. Whether you prefer typing commands or clicking buttons, this app gives you both options. You can add tasks, mark them as complete, set priorities, and delete tasks you no longer need — all in one place.

---

 ✨ Features

- ✅ *Add Tasks* — Quickly add new tasks with a title and optional description
- ✅ *View Tasks* — See all your current tasks in an organized list
- ✅ *Mark as Complete* — Mark tasks as done when you finish them
- ✅ *Delete Tasks* — Remove tasks you no longer need
- ✅ *Set Priority* — Label tasks as High, Medium, or Low priority
- ✅ *Due Dates* — Assign due dates to stay on top of deadlines
- ✅ *CLI Support* — Run the app from your terminal/command line
- ✅ *GUI Support* — Use the visual interface for a more interactive experience

---

 🖥️ Requirements

Before running this application, make sure you have the following installed:

- *Python 3.7 or higher* — [Download Python](https://www.python.org/downloads/)
- *pip* — Python's package installer (usually comes with Python)
- *tkinter* — For the GUI (included with standard Python installations)

---

 🚀 Installation

Follow these steps to get the Task Manager running on your computer:

*Step 1: Clone the repository*
bash
git clone https://github.com/your-username/task-manager.git


*Step 2: Navigate into the project folder*
bash
cd task-manager


*Step 3: Install required dependencies*
bash
pip install -r requirements.txt


*Step 4: Run the application*

For the GUI version:
bash
python main.py


For the Command-Line version:
bash
python cli.py


---

 📖 Usage 
 Using the GUI

1. Launch the app by running python main.py
2. Click *"Add Task"* to create a new task
3. Enter the task title, priority, and due date
4. Click *"Save"* to add it to your list
5. Select a task and click *"Mark Complete"* when done
6. Use the *"Delete"* button to remove a task

 Using the Command Line

bash
 Add a new task
python cli.py add "Buy groceries"

 View all tasks
python cli.py list

 Mark a task as complete (use task ID number)
python cli.py complete 1

 Delete a task
python cli.py delete 1

 Get help
python cli.py --help


---
📁 Project Structure


task-manager/
│
├── main.py            Entry point for the GUI application
├── cli.py             Command-line interface
├── task.py            Task model/class
├── manager.py         Core task management logic
├── requirements.txt   Python dependencies
└── README.md          Project documentation


- 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a new branch (git checkout -b feature/your-feature)
3. Commit your changes (git commit -m "Add your feature")
4. Push to the branch (git push origin feature/your-feature)
5. Open a Pull Request

---

 📄 License

This project is licensed under the MIT License. See the LICENSE file for more details.

---

> Built as part of a programming assignment to demonstrate project documentation using AI-assisted prompting strategies.