Manhattan++ provides different ways in which individual cells can be labelled with information.
### Types of reporting
1. [Default Output](#Default) (Reports configuration data)
2. Reporting known lead variants [gene name](#Genes)
3. Reporting known lead variants [rsids](#RSIDs)

### Default
Labels cells with configuration file, **report** field set to TRUE, enabled by default
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile)
```
![report labels](https://github.com/cgrace1978/manhplot/blob/master/images/reportbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/reportbub.pdf "Project Presentation PDF")

[Back to top](#TOP)
### Genes
The gene names of known reported peak SNPs (novel set to FALSE) from the snplist file displayed on plot, enabled with _**showgenes**_ flag set to TRUE. This overrides reporting of individual cells specified in the config file. Novel variants are displayed in the table.
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile, showgenes = TRUE)
```
![genes labels](https://github.com/cgrace1978/manhplot/blob/master/images/genesbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/genesbub.pdf "Project Presentation PDF")

[Back to top](#TOP)
### RSIDs
The SNP IDs of known reported peak SNPs (novel set to FALSE) from the snplist file displayed on plot, enabled with _**showgenes**_ flag set to TRUE and _**showrsids**_ set to TRUE. This overrides reporting of individual cells specified in the config file. Novel variants are displayed in the table.
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile, showgenes = TRUE, showrsids = TRUE)
```
![rsid labels](https://github.com/cgrace1978/manhplot/blob/master/images/rsidbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/rsidbub.pdf "Project Presentation PDF")

[Back to top](#TOP)