## Installation
1.	System Requirements
     * Ensure you have a compatible operating system and the latest version of Luscinia installed. For detailed system specifications, refer to the [Luscinia Wiki](https://github.com/rflachlan/Luscinia/wiki/Introduction).
2.	Database Access
     * If the Luscinia database is on a shared network drive, avoid opening it on two computers simultaneously to prevent data corruption.

## Inputting sounds
1.	Open Luscinia
     * Launch the Luscinia application.
2.	Select or Create a Database
     * Use ‘Database Location’ to select an existing database or click the + button to create a new database folder.
3.	Log In
     * Use the default username ‘SA’ with a blank password to log in.
4.	Add Individual
     * Click ‘Add Individual’ in the top left corner. Since individual IDs are typically unavailable, enter relevant identifiers like the population name, recording location, or group ID. Use the NewIndividual option to change associated metadata as needed (species, population, location).
5.	Add Recording
     * With the individual selected, click ‘Add Recording’ on the left sidebar. Locate your audio file on your hard drive and select it.
6.	Adjust Spectrogram Settings
     * A spectrogram should open. The default settings may not be optimal for marine mammals; adjust the following settings for improved clarity:
       * FFT length: 2048
       * Frame length: 512
       * Frame overlap: 87%
7.	Navigate the Spectrogram
     * Use the Navigation panel to explore the entire sound if the recording is too large for the main window.
8.	Select the Sound Portion
     * Highlight the section of the sound you wish to input by clicking and dragging over it. This selection does not trace the contour but determines the input portion.
9.	Save to Database
     * Click ‘Save to Database.’ A folder for the ‘Individual’ will now appear, containing a subsection for the selected recording.
10.	Edit Metadata
     * Click on the sound name to edit metadata (date, time, location, etc.) in the right panel. Remember to click ‘Save’ after changes, as the program does not auto-save.
## Contour Tracing
1.	Reopen Selection
     * Double-click on the selection name to reopen it.
2.	Adjust View Parameters
     * In the ‘Parameters’ tab, ensure ‘View elements,’ ‘View syllables,’ and ‘View signal’ are checked for proper cursor visibility during tracing.
3.	Select Measurement Mode
     * In the measurements section, set the mode to ‘elements’ and choose a brush size (5 or 10 is recommended based on signal strength).
4.	Trace the Whistle
     * Use a mouse or tablet to trace the whistle. The contour should highlight in green as you move along.
     * Follow the shape of the whistle accurately; retain any breaks in the contour. Use “Merge Elements” if necessary to combine sections later.
5.	Handle Mistakes
     * If you over-trace, use the “Erase” function to correct it. You can also select “Delete Element” to restart the tracing if needed. Be aware that erasing or merging might cause glitches; simply delete and re-trace if this occurs.
6.	Define Elements and Syllables
     * Ensure each selection has both an ‘element’ and a ‘syllable.’ Decide on criteria for grouping elements into syllables (e.g., time gaps, repeat patterns) to standardize your analysis.
7.	Measure Syllables
     * Use the click-and-drag method to measure the syllable, ensuring the red (syllable) covers the green (element) entirely.
8.	Save the Contour
     * Click ‘Save to Database’ and verify that the title appears in black (not grey). Check the side panel for the Number of Elements and Number of Syllables.
9.	Repeat for Dataset
     * Continue with the rest of your dataset following the same process.
## Analysis
1.	Access Database for Analysis
     * Open your database and click ‘Analyze’ on the left sidebar.
2.	Select Sounds to Analyze
     * Choose the sounds from the tree on the right and click ‘Add Sound.’
3.	Save Comparison for Consistency
     * If you plan to re-test a sample, select ‘Save Comparison to Database’ for consistency in sound selection.
4.	Initiate Comparison Type
     * Click ‘Next step’ to explore different comparison types, focusing on ‘Computer comparison by time warping.’
5.	Input Settings for Time Warping
     * Return to the Analysis page, select ‘Computer comparison by time warping,’ and input your settings. 
     * Weightings: 
       * Time = 10
       * Fundamental frequency = 1
       * Fundamental frequency change = 1
       * Vibrato amplitude = 0.25
       * all other weightings = 0
     * Set other parameters as follows:
       * Compression factor: 0.2
       * Minimum element length: 10
       * Time SD weighting: 1
       * Maximum warp: 100
     * Ensure to check options like ‘Weight by relative amplitude’ and ‘Dynamic warping.’ Select ‘Both’ for syllable comparison method and set 5 alignment points.
6.	Choose Statistical Analysis
     * After setting up your comparison, select statistical analyses such as ‘Distance Matrix’ or ‘Nonmetric MDS’ to visualize your data. Additional analyses can be conducted based on your project needs.
# Troubleshooting Common Luscinia Issues
1.	Database Not Opening:
     * File Path Issues: Ensure the database path is correct and that you have permission to access it. Avoid simultaneous access from multiple computers on a network or cloud drive.
2.	Audio File Not Loading:
     * File Format: Confirm that the audio file is in a supported format (WAV or AIFF).
     * Corrupt File: If an audio file doesn’t load, it may be corrupted. Try re-exporting or converting the file.
3.	Spectrogram Not Displaying Correctly:
     * Settings Adjustment: Check that the spectrogram settings (FFT length, frame overlap) are appropriate for your recordings. Adjust the settings if necessary.
4.	Trace Not Highlighting:
     * Parameter Check: Ensure that ‘View elements,’ ‘View syllables,’ and ‘View signal’ are all checked in the Parameters tab before tracing.
     * Brush Size: Ensure you have selected a suitable brush size in the measurements section.
5.	Contour Glitches:
     * If you encounter glitches after erasing or merging, delete the contour and re-trace it. Save your work frequently to avoid losing progress.
6.	Saving Errors:
     * Permissions: Ensure you have write permissions for the database folder where you are saving your recordings and contours.





















































































