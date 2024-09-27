## Installation
1. System Requirements
    * Ensure your computer meets the system requirements for DeepSqueak. DeepSqueak runs on MATLAB 2019b or later. Install the latest version of MATLAB and add DeepSqueak by cloning the repository from [GitHub](https://github.com/DrCoffey/DeepSqueak).
    * Install additional MATLAB toolboxes required by DeepSqueak, such as:
      * Signal Processing Toolbox
      * Image Processing Toolbox
      * Deep Learning Toolbox
2. Installing DeepSqueak
    * Download DeepSqueak by cloning the repository or downloading a ZIP file from GitHub.
      * Clone repository: git clone https://github.com/DrCoffey/DeepSqueak.git
    * Add the DeepSqueak folder to the MATLAB path:
      * Open MATLAB, and navigate to the DeepSqueak folder.
      * Run the script DeepSqueak.m to initialize the program.
3. Install Required Dependencies
    * Install any additional dependencies if prompted by MATLAB. Use the following command for missing packages: matlab.addons.installer(‘ToolboxName’)

## Inputting Sounds
1. Open DeepSqueak
    * Launch MATLAB and run the DeepSqueak.m file by typing DeepSqueak in the command window.
2. Load Audio Files
    * Click File > Load Audio Files from the main menu to browse and load your audio recordings. DeepSqueak supports files in WAV format.
3. Set Audio Parameters
    * After loading, set the audio sampling rate and file format parameters if required. By default, DeepSqueak assumes a 192 kHz sample rate, but adjust this according to your recording device specifications.
4. Adjust Spectrogram Settings
    * DeepSqueak will generate a spectrogram of the loaded file. You can adjust these parameters for better visualization:
      * FFT length: 1024
      * Frame length: 256
      * Overlap: 75%
5. Navigating the Spectrogram
    * Use the mouse to scroll and zoom into the spectrogram for a better view of different time and frequency segments.
6. Detecting Ultrasonic Vocalizations
    * To detect vocalizations, go to Analyze > Detect Calls.
      * Select detection parameters like Minimum Frequency, Maximum Frequency, Minimum Call Length, and Detection Threshold. These settings depend on the target vocalization range (e.g., for dolphins, typically 5-40 kHz).
## Call Detection and Contour Tracing
1. Call Detection
    * Run the automated detection by clicking Start Detection. DeepSqueak will highlight detected calls on the spectrogram.
    * You can review and manually adjust the detected regions if necessary.
2. Trace Contours
    * Once detection is complete, select Trace Calls from the analysis options to visualize the contours of detected vocalizations.
      * Adjust contour settings, such as Minimum Amplitude Threshold and Smoothing Factor, for accurate contour tracing.
3. Editing Detected Calls
    * To modify or delete incorrect call detections:
      * Edit individual call segments by clicking on them in the spectrogram and adjusting their boundaries or using the Delete Call option.
4. Saving Data
    * Once you are satisfied with the detected calls and contour traces, save your results by clicking Save Data. The output includes:
      * Call detection data (.mat format)
      * Call contour plots

## Analyzing Calls
1. Access Call Data for Analysis
    * Open previously saved call data files by going to File > Load Detection Data.
2. Running Analysis on Detected Calls
    * Under the Analysis tab, you can perform various analyses on the detected vocalizations, including:
      * Call parameters extraction: Calculates parameters such as duration, frequency, and amplitude.
      * Clustering: Classify vocalizations into different call types using machine learning algorithms.
3. Deep Learning Model for Call Classification
    * DeepSqueak includes a pre-trained deep learning model for automatic classification of vocalizations.
      * To classify detected calls, go to Analyze > Classify Calls.
      * Review classification results and adjust settings as needed.
4. Customizing Models
    * For advanced users, DeepSqueak allows you to train custom deep learning models using your own labeled datasets.
      * Go to Train > Train New Network to begin the process.

Troubleshooting Common DeepSqueak Issues
1. Audio Files Not Loading
    * File Format: Ensure that the audio files are in WAV format and are not corrupted.
    * Path Issues: Double-check the file paths to make sure MATLAB can access them correctly.
2. Spectrogram Display Issues
    * Sampling Rate Mismatch: Verify that the sampling rate set in DeepSqueak matches that of your audio recordings.
    * Display Settings: Adjust the FFT length and frame overlap settings if the spectrogram is not displaying clearly.
3. Poor Call Detection
    * Incorrect Parameters: Revisit detection parameters such as frequency range, call length, and detection threshold. Ensure that they match the vocalization type.
    * Background Noise: Excessive background noise can interfere with call detection. Preprocess audio files to reduce noise if necessary.
4. Model Errors During Classification
    * Outdated Model: Ensure the deep learning model used is compatible with the version of DeepSqueak you are running.
    * Insufficient Training Data: If using a custom model, make sure you have enough labeled examples to train the model effectively.
5. MATLAB Crashes
    * Memory Limitations: Large datasets can cause MATLAB to crash. Consider splitting large files into smaller segments or increasing your system's RAM allocation in MATLAB preferences.