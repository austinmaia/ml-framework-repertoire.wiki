# DeepSqueak User Guide
1. Install DeepSqueak
* Download DeepSqueak:
     * Visit the [DeepSqueak GitHub page](https://github.com/DeepSqueak/DeepSqueak) and download the latest release suitable for your operating system.
* Follow Installation Instructions:
     * Unzip the downloaded file and follow the provided installation instructions for your OS.
2. Open DeepSqueak
* Launch the DeepSqueak application by double-clicking the executable file or navigating to the installation directory.
3. Load Audio Files
* Access the Load Function:
     * Click on ‘File’ > ‘Open’ (or press CTRL+O).
* Select Your Audio File:
     * Navigate to the directory containing your sound files, select the desired file, and click ‘Open’.
4. Configure Analysis Settings
* Open the Analysis Settings Panel:
     * Click on the ‘Settings’ tab or icon.
* Adjust Parameters:
     * Sample Rate: Ensure the sample rate matches that of your audio file (commonly 44.1 kHz or 48 kHz).
     * Window Size: Set the analysis window size (e.g., 512 samples).
     * Overlap: Adjust the overlap percentage (e.g., 50%).
     * Frequency Range: Define the frequency range to focus on (e.g., 1-10 kHz).
5. Run Detection
* Initiate Detection:
     * Click the ‘Detect’ button to start the analysis.
     * The program will process the audio and identify potential vocalizations based on configured settings.
6. Review Detection Results
* Access the Results Window:
     * After processing, results will appear in the ‘Results’ tab.
* View Detected Events:
     * Click on individual detections to see their waveforms, spectrograms, and details.
7. Refine Detections
* Edit Detection Parameters:
     * Select a detection and use the ‘Edit’ option to adjust parameters, such as time windows or exclusion of false positives.
* Adjust Detection Thresholds:
     * Fine-tune the detection thresholds in the settings to improve accuracy.
8. Save Detection Results
* Export Your Findings:
     * Click on ‘File’ > ‘Export Results’.
     * Choose a suitable format (CSV, TXT, etc.) and specify the filename and location.
9. Export Spectrograms and Waveforms
* Save Spectrograms:
     * For selected detections, click ‘Export’ > ‘Save Spectrogram’.
     * Choose the image format (e.g., PNG, JPEG) and set the destination folder.
10. Close the Application
* After finishing your analysis, save all necessary results and close the DeepSqueak application.


## Troubleshooting Common Issues
1.	No Detections Found:
* Check Settings: Ensure that the analysis settings (sample rate, frequency range) match the audio characteristics.
* Signal Quality: Verify that the audio file contains clear vocalizations; low-quality recordings may hinder detection.
2.	False Positives:
* Adjust Thresholds: Lower the detection thresholds to minimize false detections.
* Refine Frequency Range: Focus on the frequency ranges typical of the calls you want to detect.
3.	Software Crashes or Freezes:
* Check System Requirements: Make sure your computer meets the system requirements for DeepSqueak.
* Update Software: Ensure you are using the latest version of DeepSqueak.
4.	Export Issues:
* File Format Compatibility: Ensure the file formats you are exporting to are supported and compatible with your intended use.
* Permissions: Verify you have the necessary permissions to save files in the selected directory.
5.	Spectrograms Not Displaying Correctly:
* Re-run Detection: Restarting the analysis can sometimes resolve display issues.
* Review Analysis Settings: Make sure the settings match the expected characteristics of the detected sounds.
6.	Difficulty Navigating Results:
* Use Filters: Utilize filtering options in the results window to better manage and view specific detections.
* Sort Columns: Click on column headers in the results table to sort by relevant attributes (e.g., time, frequency).