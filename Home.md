Welcome to the Machine Learning Repertoire Framework wiki!

This GitHub Wiki serves as a companion to the paper:
"Characterizing Toothed Whale Vocal Repertoires: A Comparative Review of Bioacoustic Software Tools"

![figure1](https://github.com/user-attachments/assets/31a372a9-fe10-42bc-b618-4ff0bb969f60)

# Overview
Toothed whales are among the most acoustically specialized vertebrates, but their vocal repertoires have not been thoroughly characterized in comparison to other species like songbirds and primates. Current descriptions of their vocalizations often lack standardization, making it challenging to compare across species and populations, which is critical for understanding the evolutionary, social, and environmental drivers of vocal repertoire development.

In this study, we reviewed and compared six bioacoustic software packages, many of which employ machine learning for the detection, extraction, and categorization of acoustic contours:

* Luscinia
* Beluga
* ARTwarp
* DeepSqueak
* PAMGuard
* SASLab
We applied these tools to recordings from four dolphin species to establish a set of guidelines, recommendations, and scripts for replicating the analyses and improving repertoire characterizations.

# Purpose of This Wiki
This Wiki is designed to:

* Provide step-by-step installation guides for the bioacoustic software packages discussed in the paper.
* Offer detailed user guides on how to input, process, and analyze vocalizations using these tools.
* Share scripts, code snippets, and troubleshooting tips for common challenges when analyzing bioacoustic data.
* Provide supplementary material to help users with varying levels of experience apply advanced statistical and ecological methods, such as Coupon Collector, Capture-Recapture, and Hill Numbers for estimating vocal repertoire size.


# Software Tools Overview
Below is a brief description of each tool reviewed in our study. Click on the links for detailed user guides and installation instructions:

[Luscinia](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): A bioacoustics analysis tool well-suited for manual contour detection and tracing. It features robust tools for extracting frequency and temporal features, and built-in multivariate analyses for repertoire similarity.

[Beluga](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): A semi-automated software specializing in the detection and categorization of acoustic contours. Its machine learning features strike a balance between automation and manual oversight.

[ARTwarp](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): Focuses on fully automated contour similarity-based categorization. It offers flexible settings for defining similarity thresholds, making it a powerful tool for acoustic categorization.

[DeepSqueak](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): A machine-learning-driven package for semi-automated contour detection and classification. It excels in speed and ease of use while providing accurate contour categorization across large datasets.

[PAMGuard](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): Designed primarily for passive acoustic monitoring, this tool automates call detection but may require extensive post-processing for contour extraction and categorization.

[SASLab](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): A comprehensive bioacoustic analysis package that includes fully automated detection and contour extraction tools but requires additional customization for optimal performance in vocal repertoire studies.

![Presentation1](https://github.com/user-attachments/assets/9d1236f8-37bf-48f3-820b-a63dea41f108)

# Key Findings of the Study
* Manual vs. Automated Approaches: Manual and semi-automated methods (Luscinia, Beluga, DeepSqueak) generated more usable contours than fully automated tools like PAMGuard and SASLab.

* Contour Categorization: Hard unsupervised machine learning methods (ARTwarp, DeepSqueak) categorized vocalizations into a similar number of distinct call types. DeepSqueak was faster, while ARTwarp offered greater flexibility in setting similarity thresholds.

* Repertoire Size Estimation: We demonstrated three methods for estimating repertoire size:

   * Coupon Collector
   * Capture-Recapture
   * Hill Numbers

All methods produced consistent species rankings, but we recommend the use of Hill Numbers for handling uneven sampling and calculating repertoire size and similarity.

* Multivariate Analysis: Using Luscinia’s extracted acoustic features, we conducted multivariate analyses to assess repertoire similarity. Our analysis revealed notable overlap in the frequency domain for three of the four species studied.

# How to Use This Wiki

[User Guides](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): Detailed walkthroughs on inputting, processing, and analyzing sound files using each tool.

[Supplementary Scripts](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): Ready-to-use scripts for replicating the analyses described in the paper.

[Troubleshooting](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#): Common issues and solutions encountered when working with these software tools.

# Getting Started
For researchers new to bioacoustic analysis, we recommend starting with our [Raven Pro User Guide](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#) for manual contour detection. This guide provides a straightforward introduction to the practical application of  acoustics.

For those interested in detailed manual contour tracing and multivariate analysis, [Luscinia’s User Guide](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#) is a great next step.



For any questions or contributions, please refer to the [Issues](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#) and [Contributions](https://github.com/austinmaia/ml-framework-repertoire/wiki/Home/_edit#) sections.
