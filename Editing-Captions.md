> :warning: This article is out of date and needs to be updated or deleted. :warning:

## Introduction

This article outlines the process for editing auto-generated captions.

## Editing Captions

> :warning: Note
>
> Before you do any local work, review the low-confidence cues in BoxCast and publish the captions.

- Go to the live broadcast (Dashboard > Past Broadcasts) and open the Captions tab
- Download the captions as a WebVTT file (.vtt) and move the file to `D:\Users\Tech\Documents\Captions\YYYY-MM-DD` (where `YYYY-MM-DD` is the current date)
- Open a terminal and run the caption editing script (`scripts/captions/edit_captions.py`)
    > :warning: Note
    >
    > File Explorer tends to open the folder from the previous week by default. Make sure you select the correct file to edit.
    - _NOTE_: For some reason, the file select dialog tends to open behind the terminal
    - _NOTE_: The script includes a step for removing captions during worship (since there are already lyrics). However, you might find it easier and quicker to open the VTT file in a text editor (like Notepad++) and remove the captions yourself. (There is no need to renumber the captions, just delete the unnecessary ones.)
    - See the caption timestamps in BoxCast by pressing "Edit Captions"
- An edited WebVTT file will be generated in the same directory as the input file. Upload it to all the required platforms
    - BoxCast:
        - Press the gear icon at the top right
        - Select "Replace Captions with WebVTT File"
    - Vimeo:
        - From the video manager page, select the video for which to upload captions
        - Press the `[CC]` button at the far right-hand side of the page (not the one at the bottom right corner of the video player)
        - Go to the "Settings" tab
        - Press "New file" (the `(+)` icon next to "My uploads") and select the VTT file
        - Make sure the new captions are enabled