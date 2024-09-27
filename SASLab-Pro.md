## Installation
1.	System Requirements
    * Ensure you have Avisoft SASLab Pro installed on your computer. Check the official website for compatibility and installation instructions.
2.	License Activation
    * Activate your software license upon installation, following the on-screen prompts.

## Preparing Your Audio File
1.	Open SASLab Pro
    * Launch Avisoft SASLab Pro.
2.	Load Your Audio File
    * Click on ‘File’ > ‘Open’ (or press CTRL+O) to select the audio file you wish to analyze. Supported formats include WAV and AIFF.
3.	Set Up the Spectrogram
    * Adjust the spectrogram settings as needed:
       * FFT Length: 2048 points (or as appropriate for your recording).
       * Frame Length: 512 ms.
       * Overlap: 87%.

## Performing Automatic Whistle Tracking
1.	Access Whistle Tracking Tool
    * Navigate to ‘Analysis’ > ‘Automatic Whistle Tracking’ in the menu bar.
2.	Configure Tracking Parameters
    * In the Automatic Whistle Tracking dialog, set the following parameters:
       * Frequency Range: Specify the frequency limits that encompass the whistles you wish to track (e.g., 1 kHz to 20 kHz).
       * Minimum Duration: Set a minimum duration (e.g., 50 ms) for the whistles to be included in the analysis.
       * Threshold Level: Adjust the threshold level to filter background noise effectively. Start with a value that isolates the whistles clearly.
3.	Run Whistle Tracking
    * Click ‘OK’ or ‘Run’ to initiate the whistle tracking process. The software will analyze the audio file and generate a whistle contour.
4.	Review Tracking Results
    * Once the tracking is complete, the generated contours will be displayed on the spectrogram. Zoom in to examine specific whistles in detail.

## Refining and Saving Results
1.	Edit Contours as Needed
    * If you notice inaccuracies in the tracked contours, you can manually adjust them by selecting the contour and dragging it to the correct position.
2.	Exporting Data
    * To save your tracking results, navigate to ‘File’ > ‘Export’ and choose the desired format (e.g., text file, Excel). Select which parameters to include, such as frequency, duration, and amplitude.
3.	Save Your Project
    * Ensure you save your SASLab Pro project file by clicking ‘File’ > ‘Save’ (or press CTRL+S) to preserve your work.

## Exporting as ‘.ctr’ files for ARTWarp
1.	Configure Parameters
    * On the Automatic Parameter Measurements setup screen, select ‘Duration of element’ under Temporal parameters and ‘Peak frequency’ under Spectrum-based parameters.
    * For Locations of measurements, select ‘Regular Intervals’ of 1 ms with a max entry of 1000 (this is longer than your contours are likely to be, but it’s good to make sure they’re not truncated).
2.	Export Data
    * To save your tracking results, navigate to ‘File’ > ‘Export’ and choose CSV.
3.	Reformat into .ctr files
    * Using the ‘SASLab_to_ctr.m’ script, reformat your data into individual .ctr folder for use in ARTwarp.

# Troubleshooting Common SASLab Issues
1.	Audio File Not Loading:
    * File Format: Ensure the audio file is in a supported format (WAV or AIFF). If the file is corrupted, try re-exporting it.
2.	Contours Not Displaying:
    * Parameter Check: Confirm that your frequency range and threshold settings are appropriate for the whistles in your recording. Adjust as necessary.
3.	Tracking Errors:
    * If the contours appear inaccurate, consider refining the minimum duration and threshold levels. High background noise can affect tracking accuracy; ensure the audio is clean.
4.	Performance Issues:
    * If the software runs slowly or freezes, check that your computer meets the system requirements and close any unnecessary applications to free up resources.
5.	Export Errors:
    * If you encounter issues exporting data, verify that you have permission to write to the selected destination folder and that the file format is supported.
 
