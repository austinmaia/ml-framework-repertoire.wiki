## Selection User Guide
1. Install Raven Pro
* Download Raven Pro:
     * Visit the [Raven Software Page](https://www.ravensoundsoftware.com/software/raven-pro/) and download the latest release suitable for your operating system.
* Follow Installation Instructions:
     * Unzip the downloaded file and follow the provided installation instructions for your OS.
* If you haven’t used Raven before, there are helpful tutorial videos on the [Raven website](https://ravensoundsoftware.com/video-tutorials/english/).
2. Open the File
* Launch Raven Acoustic Analysis Software.
* Open the identified file using the Default preset.
* Select “Page sound” with a page size of 30 seconds and a page increment of 100 percent.
3. Configure Your Workspace
* You will only need the spectrogram, so uncheck the box next to ‘Waveform.’
* If you'd like to add annotations, right-click on the top of any column in the selection table at the bottom of the window and select “Add Annotation Column.”
     * It's a good idea to select every whistle you see and mark the quality for filtering later. Quality scoring might look like this:
           * 4 - Highest quality whistle, high amplitude (darker on spectrogram) with no background noise.
           * 3 - High quality whistle, may have some background noise or echolocation clicks, but overall strong.
           * 2 - Medium quality, may be lower amplitude or harder to see.
           * 1 - Barely visible but present.
     * You can create a column titled “Quality.” If you want to add other information (species, group ID, behavior, etc.), you can also add a column for that. 
4. Identify Whistles
* Use the navigation arrows at the top of the screen (red) to scroll through the file and identify whistles in the species’ frequency range. Zoom in and out as needed (blue).
![raven screen](https://github.com/user-attachments/assets/4860a4ea-41e0-4e7b-86ff-c32c7b73b483)
* Select whistles by clicking and dragging to create a box around the sound. Leave a 0.5-1 second border on either side of the whistle for complete contour analysis.
![whistle selection](https://github.com/user-attachments/assets/e7ec032a-2a01-4ff5-b1be-c1652d8ba78f)
* If multiple whistles occur, select them together if they are within 20-25 ms together. If the distance is longer than that, make separate selections. You can also adjust this cutoff as needed for your study system, but just make sure you're consistent.
5. Save Selection Table

## Exporting selections
1. Preparing for Export
* With all whistles selected, you’re ready to export them. Re-open the sound file and its associated selection table to perform a quality check.
     * Ensure each selection contains:
           * At least one good whistle.
           * Adequate space on either side of the whistle.
           * If multiple whistles are present, the gap between any two is less than 0.5 seconds.
           * Quality and other annotations (if applicable) are filled out.
2. Save Selections
* Go to “File” and select “Save All Selections in Current Table As…”
* Under File Format, choose “Channels Containing Selection.”
4. Modify File Names
* In the “File Names” tab, make the following adjustments:
     * Ensure the directory points to a specific folder named after the species, not just the selections folder.
     * Change the “Sound Files” box to: [sound file name].sel.<ii>.<a>.wav
           * This will generate titles for each clip of each selection - ii is the selection number, and a represents the annotations you made.
     * Highlight your annotations in blue.
5. Finalize Export
* Click Save.
* You should now have individual sound files for each of your selections. Mark the files as complete on the Google Sheet.

