The Manhattan++ plot displays a heatmap that comprises cells which correspond to a chr:bp interval and a -log10 p-value interval. The heatmap displays the characteristics of these cells and the way this is achieved is specified in the configuration file.

For example a cell which is defined as the variants with chr:bp between chr10:1,000,000 and chr10:2,000,000 and -log10 -pvalue between 8 (1E-8) and 7 (1E-7). The configuration file determines how this cell is reported (for example the count of variants and the MAF of these variants)

![zoom](https://github.com/cgrace1978/manhplot/blob/master/images/zoom.png)

The configuration controls the types of bins which are available in the heatmap and reported in the legend.

Each bin has the following characteristics:
1. An unique index which is assigned to the bin in the heatmap
2. A lower and upper bounds of the number of variants in the bin.
3. A colour for the bin in the heatmap and the legend.
4. The type of the bin - currently val, oddchr and evenchr
5. A flag to determine whether the bins should be labelled on the heatmap (with bubble)
6. Does the bin report variants with MAF less than a certain threshold?
7. Does the bin report variants with the consequence variable set to 1?

![cells](https://github.com/cgrace1978/manhplot/blob/master/images/cells.png)