📘 Task Manager — User Guide

Welcome to the Task Manager User Guide! This guide will walk you through everything you need to know to use the application effectively, whether you are a complete beginner or an experienced user.

---
 🧭 Getting Started

Once you have installed the application (see README.md for installation steps), you have two ways to use it:

| Mode | How to Launch | Best For |
|------|--------------|----------|
| GUI (Graphical) | python main.py | Beginners, visual users |
| CLI (Command Line) | python cli.py | Advanced users, automation |

---

🖱️ GUI Guide (Graphical User Interface)

 Main Window Overview

When you open the app, you will see:

- A *task list panel* showing all your current tasks
- A *toolbar* at the top with buttons: Add, Edit, Delete, Mark Complete
- A *status bar* at the bottom showing how many tasks you have

---
 How to Add a Task

1. Click the *"Add Task"* button (or press Ctrl + N)
2. A dialog box will appear asking you to fill in:
   - *Task Title* (required) — e.g., "Submit assignment"
   - *Description* (optional) — any extra details
   - *Priority* — choose from High, Medium, or Low
   - *Due Date* (optional) — click the calendar icon to pick a date
3. Click *"Save"* to add the task to your list
4. You will see the task appear immediately in the main window

---
 How to View Your Tasks

All your tasks are displayed in the main list. You can:

- *Sort tasks* by clicking on column headers (Priority, Due Date, Status)
- *Filter tasks* using the dropdown at the top — show All, Pending, or Completed tasks
- *Search tasks* by typing in the search bar at the top right

---

 How to Edit a Task

1. Click on the task you want to edit to select it
2. Click the *"Edit"* button (or double-click the task)
3. Make your changes in the dialog box
4. Click *"Save"* to confirm your changes

---
 How to Mark a Task as Complete

1. Select the task from the list
2. Click *"Mark Complete"* button — the task will be crossed out or highlighted in green
3. Alternatively, tick the checkbox next to the task (if available)

---

 How to Delete a Task

1. Select the task you want to remove
2. Click the *"Delete"* button (or press the Delete key)
3. A confirmation message will appear — click *"Yes"* to confirm deletion

> ⚠️ *Warning:* Deleted tasks cannot be recovered. Make sure you want to delete before confirming.

---

 💻 CLI Guide (Command Line Interface)

Open your terminal (Command Prompt on Windows, Terminal on Mac/Linux), navigate to the project folder, and use the following commands:
 Adding a Task

bash
python cli.py add "Task title here"


Example:
bash
python cli.py add "Buy groceries"


You can also add priority and due date:
bash
python cli.py add "Submit report" --priority high --due 2024-12-31


---

 Viewing All Tasks

bash
python cli.py list


This will display a table with all your tasks, their IDs, status, and priorities.

---

 Marking a Task as Complete

First, find the task ID by running python cli.py list, then:

bash
python cli.py complete <task_id>


Example:
bash
python cli.py complete 3


---

 Deleting a Task

bash
python cli.py delete <task_id>


Example:
bash
python cli.py delete 3


---

 Getting Help

If you ever forget a command, just type:

bash
python cli.py --help


---

💡 Tips for Getting the Most Out of Task Manager

- *Use priorities wisely* — Mark only truly urgent items as High to avoid everything feeling urgent
- *Set due dates* — Even rough dates help you plan ahead
- *Review your list daily* — Spend 5 minutes each morning to check what's due
- *Delete completed tasks regularly* — Keeps your list clean and manageable

---

 ❓ Frequently Asked Questions (FAQ)

*Q: I get an error when running the app. What should I do?*
A: Make sure Python is installed correctly and you have run pip install -r requirements.txt. Also confirm you are in the correct project folder.

*Q: Can I use the app on Windows, Mac, and Linux?*
A: Yes! The app works on all major operating systems as long as Python is installed.

*Q: My tasks disappeared after closing the app. Why?*
A: Make sure the app is saving to a file correctly. Check that tasks.json or the database file exists in the project folder.

*Q: Can I have more than one task with the same name?*
A: Yes, tasks are identified by their unique ID, not their title. You can have multiple tasks with the same name.

---

 🆘 Getting Help

If you run into any issues not covered in this guide:

- Check the project's README.md file
- Open an issue on the GitHub repository
- Contact your instructor or project supervisor

---

> This user guide was created as part of an AI-assisted documentation exercise, demonstrating user-centered prompting strategies for technical writing.