 ❓ Task Manager — Frequently Asked Questions (FAQ)

This document answers the most common questions users have about installing, using, and troubleshooting the Task Manager application.

---

🔧 Installation Questions

*Q1: What do I need to install before running the Task Manager?*
You need Python 3.7 or higher installed on your computer. You can download it for free from python.org. Once Python is installed, run pip install -r requirements.txt inside the project folder to install all other dependencies.

*Q2: How do I know if Python is already installed on my computer?*
Open your terminal or command prompt and type:
bash
python --version

If Python is installed, it will show the version number (e.g., Python 3.10.5). If not, you will get an error message and will need to install it.

*Q3: The app won't open. What should I do?*
Try the following steps in order:
1. Make sure you are inside the correct project folder in your terminal
2. Confirm Python is installed by running python --version
3. Run pip install -r requirements.txt again to ensure all packages are installed
4. Try running python main.py again

*Q4: Does the Task Manager work on Windows, Mac, and Linux?*
Yes! The application is compatible with all three major operating systems as long as Python 3.7 or higher is installed.

*Q5: I get a "tkinter not found" error when launching the GUI. How do I fix this?*
Tkinter comes built into most Python installations. If it is missing, reinstall Python from python.org and make sure to check the option that includes tkinter during installation. On Linux, you can install it separately by running:
bash
sudo apt-get install python3-tk


---

 📝 Using the Application

*Q6: How do I add my first task?*
In the GUI, click the *"Add Task"* button, fill in the task title and any optional details, then click *"Save"*. In the CLI, type:
bash
python cli.py add "Your task title here"


*Q7: Can I edit a task after I have created it?*
Yes. In the GUI, select the task from the list and click the *"Edit"* button. Make your changes and click *"Save"*. In the CLI, use the edit command followed by the task ID number.

*Q8: How do I find a task's ID number?*
Run the following command in the terminal to see all tasks with their ID numbers:
bash
python cli.py list


*Q9: Can I have two tasks with the same name?*
Yes. Tasks are tracked by a unique ID number, not by their title, so duplicate names are allowed.

*Q10: What do the priority levels mean?*
- *High* — Urgent tasks that need to be done as soon as possible
- *Medium* — Important tasks but not immediately urgent
- *Low* — Tasks that can be done whenever time allows

*Q11: How do I mark a task as complete?*
In the GUI, select the task and click *"Mark Complete"*. In the CLI, run:
bash
python cli.py complete <task_id>

Replace <task_id> with the actual ID number of your task.

*Q12: Can I undo a deletion?*
No. Once a task is deleted, it cannot be recovered. Always double-check before confirming a deletion.

---

 💾 Data & Saving

*Q13: Where are my tasks saved?*
Tasks are saved locally on your computer in a file called tasks.json inside the project folder. This file is created automatically the first time you add a task.

*Q14: My tasks disappeared after I closed the app. Why?*
Check that the tasks.json file exists in your project folder. If it is missing, the app may not have saved correctly. Make sure you are not running the app from a read-only location on your computer.

*Q15: Can I back up my tasks?*
Yes. Simply copy the tasks.json file to another location (such as a USB drive or cloud storage) to keep a backup.

*Q16: Can I transfer my tasks to another computer?*
Yes. Copy the tasks.json file from your current computer and paste it into the project folder on the new computer.

---

 🖥️ GUI vs CLI Questions

*Q17: What is the difference between the GUI and the CLI?*
The GUI (Graphical User Interface) is a visual window with buttons and menus — easier for beginners. The CLI (Command Line Interface) requires typing commands in a terminal — faster for experienced users.

*Q18: Which version should I use?*
If you are new to the app, start with the GUI. If you are comfortable with the terminal and want to work faster, use the CLI.

*Q19: Do both versions share the same tasks?*
Yes. Both the GUI and the CLI read from and save to the same tasks.json file, so your tasks are always in sync.

---

 🆘 Still Need Help?

If your question is not answered here:

- Re-read the *README.md* for installation help
- Check the *User Guide* for detailed usage instructions
- Open an issue on the GitHub repository
- Contact your instructor or project support team

---

> This FAQ document was generated as part of an AI-assisted documentation exercise using user-centered prompting strategie