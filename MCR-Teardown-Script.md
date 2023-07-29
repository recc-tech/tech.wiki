## Introduction

The MCR teardown script guides the user through the tasks that need to be performed after each gathering and automatically performs certain steps. This article explains how to use that script.

## Starting the Script

There should be a desktop shortcut called "MCR Teardown." Double-click on this to get started.

Alternatively, you can start the script directly in the command line. Open a terminal, move to the directory `D:\Users\Tech\Documents\tech\scripts` using the `cd` command, and run `mcr_teardown.py`. To see what arguments can be provided, run `python mcr_teardown.py --help`.

## Credentials

If the script fails to connect to a service it needs (e.g., BoxCast or Vimeo), it may ask you to re-enter the credentials. The credentials are stored in Bitwarden in the "RECC Production Team" collection. Ask Josiah or Louis if you don't have access.
