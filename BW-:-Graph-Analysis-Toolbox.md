# **Instructions:**
1. Download the tooblox from GitHub and open MATLAB in the B/W toolbox folder.
2. Type BW in the MATLAB command line and press Enter.
![Type BW to run toolbox](https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/001.png)
3. Define the threshold between 0 and 1 asked by B/W toolbox in the command line. For instance, 0.2 is a good choice. This threshold is applied to correlation values when counting the B/W connections.
![Define threshold, usually 0.2 is fine](https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/002.png)
4. Select the folder (which must be already created) in which the results will be saved.
5. Select the .mat file which includes the correlation values per subject and ROIs names. This file is the CONN toolbox output. If you would like to create your own .mat file instead of using CONN result, you need to respect the naming convention of CONN .mat file.
    a. If you create your own .mat file instead of CONN toolbox results, your file needs to have a structure called “Z” which is a 3D matrix (m by m by s ) including scores (correlation scores i.e.) per subject. m is the number of ROIs (nodes) and s in the number of subjects (samples). For examples, in an experiment, there are 47 nodes and 96 samples which results in a 47x47x96 matrix. 

    b. The scores (correlation scores must be normalized between 0 and 1).
6. Select the excel file which includes the information about the order of ROIs and number of Modules. (See Appendix and attachment)
7. If your MATLAB supports Parallel Computing toolbox, you enter “1” if not enter “2”. Due to some version conflict, the Parallel Computing may not work properly. You are encouraged to run B/W without Parallel Computing toolbox.
![You need to enter 1 for parallel processing or enter 2 for normal processing](https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/003.png)
8. To run this code, you need to use a PC (Windows) with a Microsoft Excel already installed.
9. The toolbox generates four sets of results:

    a. Between and Within Measures per subject

        *. File name: Subject_???.xlsx (Subject_1.xlsx for subject #1)

    b. Summary of B/W measures for all subjects in one file

        *. Summary_report.xlsx

    c. Correlation values for all subjects stored in one excel file

        *. CorrMat_allsubjects.xlsx

    d. Matlab structure including all the results mentioned above

        *. BW_results.mat

10. If you have the parallel computing toolbox installed in MATLAB, the code will run in parallel for when generating per subject file.
11. Do not open or close Excel while the code is running.
12. The toolbox provides you an option to re-assign the networks and also an option of using sub networks. All you need to do is to update / correct your excel file. See the Appendix for more information.
![You select the output folder (left).](https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/004.png)
![Select the .mat file (CONN result) (left). ](https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/005_01.png)
![Select the excel file including ROIs and Modules information)(Right)]
(https://github.com/samansarraf/BW_Toolbox/blob/WikiImages/005_02.png)

# **Appendix:**

Between and Within Measures definition: (The equivalent of excel functions is provided, see also the example attached)

**MeanCorr**=AVERAGEIF(B2:B27,">0") 

Average of correlations between a given ROI (column in the excel file) and all other ROIs (within and between modules).

**MeanCorr_W**=AVERAGEIF(B2:B9,">0")

Average of correlations for a given ROI (column in the excel file) within a module or network	

**MeanCorr_B**=AVERAGEIF(B10:B27,">0")

Average of correlations between a given ROI (column) and other modules or networks meaning that we take average over the correlations of a given ROI with the ROIs which belong to the other modules (that they do not belong to the network of the given ROI)

**MeanCorr_All** =AVERAGEIF(C3:I27,">0")

Average of correlations between a given ROI (the corresponding block) and all other ROIs (within and between networks)

**Within**=COUNTIF(B2:B9,">0.2")

The number of correlations for a given ROI within a network greater than threshold (0.2)

**Between**=COUNTIF(B10:B27,">0.2")

The number of correlations for a given ROI between networks greater than threshold (0.2)

**Total Possible_within**

Number of all ROIs within a network - 1 (Assumed there is no connection between a given ROI and its self)


**Total Possible_between**

Number of all ROIs in other networks (Counting all possible connections between a given ROI and all ROIs out of that network)

**Avg_W**= Average of number of Connections within a module divided by all possible connections

**Avg_B**= Average of number of Connections within a module divided by all possible connections

**Total**= Total number all ROIs having correlation values greater than threshold
