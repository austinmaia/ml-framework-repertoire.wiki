# _**PAMGuard User Guide**_
1. Install PAMGuard
 * Download PAMGuard: Ensure you have the latest version from the [PAMGuard website](http://www.pamguard.org/).
 * Follow Installation Instructions: Complete the installation as per your operating system (Windows, macOS, or Linux).
2. Open PAMGuard
 * Launch PAMGuard by double-clicking its icon or navigating to the installation folder.
3. Load Audio Files
  * Load Data Function:
       * Click on ‘File’ > ‘Load Data’ (or press CTRL+L).
  * Select Your File:
       * Navigate to your audio clips, select the desired file, and click ‘Open’.


## Whistle and Moan Detector

1. Select the Whistle and Moan Detector
  * Add Module:
       * In the main interface, go to the ‘Analysis’ section.
       * Click ‘Add Module’ and choose ‘Whistle and Moan Detector’ from the list.
2. Configure Detector Settings
  * Adjust Parameters:
       * Click on the ‘Whistle and Moan Detector’ module to access its settings.
       * Frequency Range: Set this based on expected whistle frequencies (e.g., 1-20 kHz).
       * Detection Threshold: Fine-tune this to minimize false positives (start around 0.1 to 0.5).
       * Minimum Duration: Set to filter out short, irrelevant sounds (initially try 0.1 seconds).
3. Run the Detector
  * Start Detection:
       * Click the ‘Run’ button to initiate the detection process.
       * PAMGuard will analyze the audio file for whistles and moans based on your settings.
4. View Detection Results
  * Access Results:
       * After processing, results will appear in the ‘Results’ window.
       * Click on individual detections to view their details and spectrograms.
5. Refine Detected Events
  * Editing Detections:
       * Select a detection and click the ‘Edit’ button to modify parameters or manually exclude false positives.
6. Save Detection Results
  * Export Findings:
       * Click on ‘File’ > ‘Save Results’.
       * Choose a file format (CSV, TXT, etc.) and specify a filename and location.
7. Export Spectrograms
  * Save Specific Spectrograms:
       * Select a detection and click ‘Export’ > ‘Save Spectrogram’.
       * Choose the image format (e.g., PNG, JPEG) and destination.
8. Close the Module
  * Exit Module:
       * Click the ‘X’ in the corner of the Whistle and Moan Detector module to close it.
9. Repeat Analysis for Multiple Files
  * For additional audio clips, repeat steps 3-11, adjusting settings as necessary for each recording.


## ROCCA Module
1. Add the ROCCA Plugin
  * Access the Module:
       * In the ‘Analysis’ section, click ‘Add Module’ and select ‘ROCCA’ from the list.
2. Configure ROCCA Settings
  * Set Parameters:
       * Open the ROCCA module and adjust settings:
           * Detection Threshold: Set a value to control sensitivity.
           * Minimum Duration: Specify the minimum length for detections (e.g., 0.2 seconds).
           * Frequency Range: Configure based on the expected frequency of the calls you’re analyzing (e.g., 1-15 kHz).
3. Load Audio for ROCCA
  * Load Audio Data:
       * Ensure your audio file is loaded as described in step 3 of the Whistle and Moan Detector section.
4. Run ROCCA Analysis
  * Start Analysis:
       * Click ‘Run’ in the ROCCA module to process the audio.
       * The plugin will analyze the sound data and generate detections.
5. View ROCCA Results
  * Access Results:
       * Detected events will appear in the ‘Results’ window. Click on individual detections to see spectrograms and detailed information.
6. Refine ROCCA Detections
  * Edit Results:
       * Similar to the Whistle and Moan Detector, you can refine ROCCA detections by selecting and editing them as needed.
7. Save ROCCA Results
  * Export Findings:
       * Click ‘File’ > ‘Save Results’ to save ROCCA detection results in your desired format.

## Troubleshooting Common Issues
1.	No Detections Found:
  * Check Settings: Ensure both the Whistle and Moan Detector and ROCCA settings are correctly configured.
  * Signal Quality: Confirm the audio file is clear; low-quality recordings may not yield results.
2.	False Positives:
  * Adjust Threshold: Lower detection thresholds to refine results.
  * Narrow Frequency Range: Focus on the expected frequency range for the calls being detected.
3.	Software Crashes or Freezes:
  * Check Resources: Ensure your system meets requirements and close unnecessary applications.
  * Update Software: Always use the latest version of PAMGuard.
4.	Export Issues:
  * File Format Errors: Ensure compatibility with the formats you are trying to save in.
  * Permissions: Verify you have write access to the directory you are saving to.
5.	Spectrogram Not Displaying Correctly:
  * Re-run Analysis: Restarting the detection process can resolve display issues.
  * Review Frequency Settings: Ensure settings match expected frequencies of detected sounds.
6.	Difficulty Navigating Results:
  * Utilize Filters: Use filtering options in the results window to manage detected events effectively.
  * Sort Columns: Click on column headers to organize results by relevant criteria.




































































































