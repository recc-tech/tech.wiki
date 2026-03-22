## Problem Statement

ProPresenter 7 works most reliably with high-resolution images. While it has a native PowerPoint (.pptx) conversion tool, it is currently in beta and prone to formatting errors. Additionally, our FOH Visuals workstation does not have a Microsoft Office license. 

**Standard Workflow:** Open the `.pptx` in **LibreOffice Impress**, export as a `.pdf`, and then use the terminal to batch-convert .pdf pages to high-quality images (`.png`).

## Procedure

### 1. Prerequisites
Ensure the **Poppler** library is installed via Homebrew:
```zsh
brew install poppler
```

### 2. Batch Convert PDF to Images
Navigate to the folder containing the PDF in the Terminal and run the following:

```zsh
pdftoppm -png -r 300 "filename.pdf" slide
```

**Breakdown of the command:**
* `-png`: Sets the output format to PNG (best for ProPresenter).
* `-r 300`: Sets the resolution to 300 DPI (ensures text is crisp on the big screens).
* `"filename.pdf"`: The source file.
* `slide`: The prefix for the output files (e.g., *slide-1.png*).

> [!TIP]
>Target the dedicated `"ProPresenter Assets"` directory (`cd "ProPresenter Assets"`) before running the command, as we assume that the setup script has already placed the original file in that location, and the same is true for the .pdf file that was exported. Otherwise, target the directory where the .pdf file was exported to.

### 3. Add Images to ProPresenter

Now, simply select all of the exported images and bring them into a ProPresenter document by clicking and dragging.
