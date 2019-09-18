# Configuration file

The configuration controls the types of bins which are available in the heatmap and reported in the legend.

Each bin has the following characteristics:
1. An unique index which is assigned to the bin in the heatmap
2. A lower and upper bounds of the number of variants in the bin.
3. A colour for the bin in the heatmap and the legend.
4. The type of the bin - currently val, oddchr and evenchr
5. A flag to determine whether the bins should be labelled on the heatmap (with bubble)
6. Does the bin report variants with MAF less than a certain threshold?
7. Does the bin report variants with the consequence variable set to 1?