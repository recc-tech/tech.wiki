## Introduction

The MCR teardown script guides you through the tasks that need to be performed after each gathering and automatically performs certain steps. This article explains how to use that script.

## Starting the Script

There should be a desktop shortcut called "MCR Teardown." Double-click on it to get started. The script should then ask you to enter certain pieces of information it needs: the title and series of today's message and the URL of today's event in BoxCast.

If you encounter a problem, see the [troubleshooting guide](https://github.com/recc-tech/tech/wiki/MCR-Visuals-Troubleshooting#a-custom-script-failed-to-start).

## Using the Script

The script will open a window with three sections:
1. *Action Items*. These are the things you need to do. Press the "Done" button whenever you've completed one of these tasks. You can complete the tasks in this list in whatever order you want to. Tasks that you cannot yet complete will not be shown. For example, if the video of the gathering hasn't been uploaded to Vimeo yet, then you won't be able to upload the captions to Vimeo and so the script won't show that task in the action items section. Once the prerequisites for that task (in this example, generating the captions and uploading the video to Vimeo) have been completed, the task will be added to the action items section (if it isn't done automatically).
2. *Task Statuses*. This shows all the tasks that need to be completed, the status of the task (not started, running, waiting for the user, or done), and a brief message explaining what's happening.
3. *Problems*. Warnings and errors will appear here when something unusual happens. They usually won't be a big deal, but it's still a good idea to double-check that the affected task was completed properly.

## Credentials

The script will try to connect to BoxCast and Vimeo to complete certain tasks automatically. If it fails to log in to those services, it will assume it has invalid credentials and will ask you to re-enter the credentials. Credentials are stored in Bitwarden in the "RECC Production Team" collection. Ask Josiah or Louis if you don't have access.

## The Task List

The script gets the list of tasks from [tasks.json](https://github.com/recc-tech/tech/blob/main/scripts/mcr_teardown/tasks.json). You can add new tasks here or edit existing ones if you find them unclear. After editing the task list, run the command `python mcr_teardown.py --no-run`. This will read the task file and output an error if there's anything wrong with it, but it will not run the tasks. You may also want to edit the checklist: [mcr-video-teardown.md](https://github.com/recc-tech/tech/blob/main/checklists/weekly/mcr-video-teardown.md).
