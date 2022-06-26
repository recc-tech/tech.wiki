This article outlines the process for editing auto-generated captions.

> :warning: Note
>
> Before you do any local work, review the low-confidence cues in BoxCast and publish the captions.

# Downloading the captions
- Go to the live broadcast (Dashboard > Past Broadcasts) and open the Captions tab
- Download the captions as a WebVTT file (.vtt) and move the file to `D:\Users\Tech\Documents\Captions\`
- Open a terminal and run the caption editing script (`scripts/captions/edit_captions.py`)
    - _NOTE_: For some reason, the file select dialog tends to open behind the terminal
    - See the caption timestamps in BoxCast by pressing "Edit Captions"
- An edited WebVTT file will be generated in the same directory as the input file. Upload this to BoxCast by pressing the gear icon at the top right and selecting "Replace Captions with WebVTT File"