# Task Manager

**Python 3 · Tkinter · JSON**

A desktop task list with a companion command-line interface. Add a task from the terminal, then open the desktop app to edit its title or pin it to the top.

## Choose an interface

| Desktop | Terminal |
| --- | --- |
| `python gui_task_manager.py` | `python main.py` |
| Edit, pin and unpin tasks alongside the core actions. | Add, list, remove, complete and reopen tasks. |
| Requires Tkinter. | Uses the Python standard library. |

Run either command from the repository root. On systems with a separate Python 3 executable, use `python3`. Run `python -m tkinter` to check whether the desktop toolkit is installed.

## Try it

1. Start the terminal app, add a task named **Review pull request**, then quit.
2. Open the desktop app and pin the task. Mark it as done and close the window.
3. Reopen the terminal app and list the tasks to check that the change persisted.

## How the two interfaces share data

[main.py](main.py) handles the terminal menu and reads and writes `tasks.json` beside the script. [gui_task_manager.py](gui_task_manager.py) imports the same storage functions. Older records without a pin flag load as unpinned.

Use one interface at a time to avoid overwriting changes. The JSON file is tracked in this repository, so review its contents before committing personal tasks.
