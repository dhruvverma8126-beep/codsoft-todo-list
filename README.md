# codsoft-todo-list
To-Do List Application (Python)

Overview

This is a simple command-line To-Do List application developed in Python. It allows users to manage their daily tasks efficiently by adding, viewing, updating, marking tasks as completed, and deleting tasks.

Features

Add new tasks
View all tasks
Mark tasks as completed
Update existing tasks
Delete tasks
User-friendly menu-driven interface
Requirements

Python 3.x
How to Run

Save the code in a file named "todo.py".
Open a terminal or command prompt.
Navigate to the folder containing the file.
Run the program using:
python todo.py

Menu Options

Add Task
Allows the user to add a new task to the list.

View Tasks
Displays all tasks along with their completion status:

✔ = Completed
✘ = Not Completed
Mark Task Done
Marks a selected task as completed.

Update Task
Modifies the description of an existing task.

Delete Task
Removes a selected task from the list.

Exit
Closes the application.

Data Structure Used

The application stores tasks in a list of dictionaries.

Example:

tasks = [ {"task": "Complete Assignment", "done": False}, {"task": "Buy Groceries", "done": True} ]

Exception Handling

The program handles:

Invalid menu choices
Non-numeric input
Invalid task numbers
Sample Output

===== TO-DO LIST =====

Add Task
View Tasks
Mark Task Done
Update Task
Delete Task
Exit
Choose option: 1 Enter task: Complete Python Project Task added!

Future Improvements

Save tasks to a file
Load tasks automatically on startup
Add task priorities
Add due dates
GUI version using Tkinter
Author
Dhruv Verma
