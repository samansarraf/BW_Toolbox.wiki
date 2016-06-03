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
