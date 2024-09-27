# Installation
1. To use the source code versions of Beluga and ARTwarp in MATLAB, you need [MATLAB 2015a or earlier](https://www.mathworks.com/downloads/web_downloads/get_release?release=R2015a).
    * Once you have that installed, you can find the source code for both programs [here](https://soundanalysis.wp.st-andrews.ac.uk/).
    * The ARTwarp team and the Dolphin Acoustic Vertically Integrated Project have also been posting updated scripts on their [GitHub](https://github.com/dolphin-acoustics-vip/artwarp).
2. If you want to use the Standalone versions, you can do so by installing the MATLAB Runtime Compiler [MCR](https://www.mathworks.com/products/compiler/matlab-runtime.html) for 2015a. This is free!
    * After you have installed that, you can [download the standalone versions of the software](https://soundanalysis.wp.st-andrews.ac.uk/).


# Beluga Contour Extraction Guide
1. Prepare Your Selections
    * Ensure your selections have been saved as individual sound clips from Raven.
2. Open Beluga
    * Launch Beluga (either as a standalone application or through MATLAB).
3. Load Your Sound Clip
    * Click on ‘File’ > ‘Load Sound’ (or press CTRL+O) and navigate to the sound clip you want to analyze.
4. Calculate the Spectrogram
    * Click on ‘Analysis’ > ‘Calculate Spectrogram’ (or press CTRL+G) to display the spectrogram. You can accept the default settings by clicking OK, unless you have specific preferences.
       * These are the default settings at time of writing: FFT length = 2048 points; frame length = 512; frame overlap = 87%; harmonics were not included. 
5. Filter Selections if Needed
    * If necessary, draw a box around your contour (or part of it) and go to ‘Analysis’ > ‘Filter Selection’ (or press CTRL+F). This can help if you have clicks in the background or a lower signal-to-noise ratio.
6. Draw a Box Around the Whistle
    * Draw a box around the fundamental frequency of the whistle. Try to get as close to the edges as possible. It's better to initially draw it a bit short (missing the beginning or end) and add to it later, since you cannot erase in Beluga but can always add more.
7. Extract the Contour
    * Click on ‘Analysis’ > ‘Extract Contour’ (or press CTRL+X).
       * In the pop-up window, select the ‘Peaks’ extraction method and ensure ‘Include Harmonics’ is not selected.
       * A thin white line should appear along the center of your whistle contour.
8. Edit Contours as Needed
    * If you encounter issues with your contour (e.g., it jumps to a harmonic or echolocation click, or a section is missing), draw a box around the section you want to select and click on ‘Analysis’ > ‘Edit Contour’ (or press CTRL+E).
       * If you need to start over completely, simply perform ‘Extract Contour’ again to reset the extraction process.
9. Save the Contour
    * When satisfied with your whistle, click on ‘File’ > ‘Save Contour’ (or press CTRL+S) to save your work.
10. Handling Multiple Whistles
    * If you have multiple whistles in one sound file:
       * Finish working on one whistle and save it before moving to the next. Beluga does not allow two contours to be open at once.
       * When saving contours, remember to add a suffix (e.g., ‘.1’ or ‘_1’) to the end of the filename. Beluga does not do this automatically, which could lead to overwriting previously saved whistles.

## Troubleshooting Common Beluga Issues
1.	Spectrogram Not Displaying:
       * Settings Check: Ensure you have correctly calculated the spectrogram and that the display options are set to show the spectrogram view.
       * File Compatibility: Verify that the sound clip format is supported by Beluga (typically WAV or AIFF).
2.	Contour Extraction Issues:
       * Extraction Method: Double-check that you selected the ‘Peaks’ extraction method and that ‘Include Harmonics’ is unchecked.
       * Signal Quality: If the contour appears erratic or skips parts, consider filtering the selection first to enhance signal clarity. 
       * Tail at the end jumping to bottom: If you select too much outside of the start or end of the whistle, you might see a white vertical line to the bottom of the spectrogram. In this case, it's best to start from scratch and extract again as opposed to editing.
3.	Cannot Edit Contour:
       * Selection Box: Make sure you have drawn a proper box around the area you want to edit before clicking ‘Edit Contour’. If nothing is selected, the option will be inactive.
       * Restart Extraction: If edits are not working as expected, you can restart the contour extraction by performing ‘Extract Contour’ again.
4.	Multiple Whistles Overlapping:
       * If you have multiple whistles overlapping, it is sometimes possible to extract contours from at least one of them! If there is a difference of amplitude that is consistent throughout each whistle (i.e. one is reliably louder than the other) and you can reliably differentiate them, you can select a portion of one where they're _not_ overlapping and then add on smaller segments using 'Edit' until the entire contour is selected.
5.	Saving Errors:
       * Permissions: Confirm that you have write permissions for the folder where you are saving your contours.
       * Overwriting: If you are working with multiple whistles per file, make sure that you're getting the correct number of .ctr files. If you have too few in your folder, it's possible you're overwriting.

# ARTwarp
1. Run ARTwarp (either by opening the standalone version or by doing 'File > Set Path' to the source code location and typing 'ARTwarp' in the console).
2. Load Frequency Contours
    * Click on 'File' > 'Load Frequency Contours' and use the pop up to navigate to the folder containing your '.ctr' files.
3. Categorize Whistles
    * Click on 'File' > 'Run Categorisation'
    * Decide on the vigilance that you want to use. In our work, we've found that 96% vigilance works the best for 1 or 2 species and 95% vigilance works best for 3 or 4 species. If you want to decide what Vigilance works best for your particular dataset, run ARTwarp over a range of Vigilance ranges and go through the 'vrc_artwarp.m' script on this GitHub to optimize for your dataset.
    * Enter in the desired settings for Categorization.
          **  Bias = 0.00000100
          * Learning Rate = 0.100
          * Maximum Number of Categories = The number of contours you're inputting (so that there is room for every whistle to be its own category, if need be)
          * Maximum Number of Iterations = 100
          * Resample Contours = 10.00 ms
4. Save Output
    * ARTwarp will automatically save your output in the same directory as your contour files with the filename 'ARTwarp[vigilancerate]_[runnumber].mat'. 
    * If you also want a .csv version of your results, you can click 'File' > 'Save Categorisation' if you are in the standalone version. If you are running the program in MATLAB, you can type the following line into the console:
           writetable(struct2table(DATA), '[desired file name].csv')
## Troubleshooting Common Beluga Issues
1.	File Not Loading:
    * File Format: Ensure the input files are in a supported format (.ctr).
    * Path Issues: Check that the file path does not contain any special characters or spaces.
2.	Analysis Not Running:
    * Settings Check: Confirm that all required settings are configured correctly before running the analysis.
    * MATLAB Errors: Look for any error messages in MATLAB’s command window that might indicate missing dependencies.
    * .ctr file issues: Sometimes there will be one or two corrupted .ctr files that display a length of 0 that cause issues with ARTwarp. If ARTwarp randomly stops in the middle of a run and will not restart, try running the ‘find_problem_contours.m’ script that is located on the project GitHub.
3.	Output Not Displaying:
    * Display Options: Ensure you have the correct display settings enabled to visualize the analysis output – sometimes you might need to plot the output separately for a large dataset.
4.	Export Errors:
    * Permissions: Verify that you have write permissions for the destination folder where results are being saved.
    * File Naming Conflicts: If you encounter issues, ensure that file names are unique to prevent overwriting previous results.
5.	Performance Issues:
    * Memory Management: Close other applications to free up memory if ARTwarp is running slowly.
    * Data Size: For large datasets, consider processing smaller segments to improve performance or try the updated ARTwarp iteration on their [GitHub](https://github.com/dolphin-acoustics-vip/artwarp).




