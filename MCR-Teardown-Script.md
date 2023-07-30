## Introduction

The MCR teardown script guides you through the tasks that need to be performed after each gathering and automatically performs certain steps. This article explains how to use that script.

## Starting the Script

There should be a desktop shortcut called "MCR Teardown." Double-click on it to get started. The script should then ask you to enter certain pieces of information it needs: the title and series of today's message and the URL of today's event in BoxCast.

Alternatively, you can start the script directly in the command line. Open a terminal, move to the directory `D:\Users\Tech\Documents\tech\scripts` using the `cd` command, and run `mcr_teardown.py`. If you run the script from the command line, you can directly provide the required information (message series and title, BoxCast event URL) as command-line arguments. This may be more reliable than entering them via the GUI. You can also pass other parameters to make the script use a text interface instead of a GUI, show the browser windows it uses when automatically working on BoxCast, etc. To see all the command-line arguments that can be provided, run `python mcr_teardown.py --help`.

## Using the Script

The script will open a window with three sections:
1. *Action Items*. These are the things you need to do. Press the "Done" button whenever you've completed one of these tasks. You can complete the tasks in this list in whatever order you want to. Tasks that you cannot yet complete will not be shown. For example, if the video of the gathering hasn't been uploaded to Vimeo yet, then you won't be able to upload the captions to Vimeo and so the script won't show that task in the action items section. Once the prerequisites for that task (in this example, generating the captions and uploading the video to Vimeo) have been completed, the task will be added to the action items section (if it isn't done automatically).
2. *Task Statuses*. This shows all the tasks that need to be completed, the status of the task (not started, running, waiting for the user, or done), and a brief message explaining what's happening.
3. *Problems*. Warnings and errors will appear here when something unusual happens. They usually won't be a big deal, but it's still a good idea to double-check that the affected task was completed properly.

## Credentials

The script will try to connect to BoxCast and Vimeo to complete certain tasks automatically. If it fails to log in to those services, it will assume it has invalid credentials and will ask you to re-enter the credentials. Credentials are stored in Bitwarden in the "RECC Production Team" collection. Ask Josiah or Louis if you don't have access.

## The Task List

The script gets the list of tasks from [tasks.json](https://github.com/recc-tech/tech/blob/main/scripts/mcr_teardown/tasks.json). You can add new tasks here or edit existing ones if you find them unclear.

### Editing the Task List

After editing the task list, run the command `python mcr_teardown.py --no-run`. This will read the task file and output an error if there's anything wrong with it, but it will not run the tasks. You may also want to edit the checklist: [mcr-video-teardown.md](https://github.com/recc-tech/tech/blob/main/checklists/mcr-video-teardown.md).

### The Format of the Task List

The script expects the task list to be a JSON object with the following structure:
```
{
    "before": [
        {"name": "task1", "description": "Task 1", "depends_on": []}
    ],
    "tasks": [
        {"name": "task2", "description": "Task 2", "depends_on": []},
        {"name": "task3", "description": "Task 3", "depends_on": ["task2"]}
    ],
    "after": [
        {"name": "task4", "description": "Task 4", "depends_on": []}
    ]
}
```

The `before` tasks will be run first. Once *all* the `before` tasks are completed, the tasks in the `tasks` list will be run. Finally, once all the tasks in the `tasks` list are done, the tasks in the `after` list will run.

Each task has the following structure:
```
{
    "name": "name_of_the_task",
    "description": "An explanation of what to do.",
    "depends_on": ["a_prerequisite_for_this_task", "another_prerequisite"]
}
```

- The `name` field must be unique. It is used to identify tasks in the `depends_on` list.
- The `description` is the text that will be shown in the "Action Items" section of the GUI. It is an explanation of what to do to complete this task. For example, "On Vimeo, upload the captions and make sure they are enabled." Don't go into too much detail on *how* to complete the task. If a lengthy explanation is needed, add an article to this wiki instead and put the link in the task description. This makes the information more easily accessible if it's needed in other contexts, and GitHub's user interface is much nicer than the little Python GUI.
- The `depends_on` field is a list of tasks that must be completed before the current task can be completed. For example, the video must be uploaded to Vimeo and captions must be edited and published before the captions can be uploaded to BoxCast.

### Automating Tasks

You can automate any task by writing a Python function with the same name as the task in [tasks.py](https://github.com/recc-tech/tech/blob/main/scripts/mcr_teardown/tasks.py). If the function expects inputs, the script will automatically find corresponding arguments using the `FunctionFinder` object created in [mcr_teardown.py](https://github.com/recc-tech/tech/blob/main/scripts/mcr_teardown.py). If the function raises an exception and does not catch it, then the script will record that error in the "Problems" section of the GUI and add the task to the "Action Items" section so that the user can complete it manually.
