Manhattan++ provides different ways in which individual cells can be labelled with information.
### Types of reporting
1. Configuration file, [report flag](#Report)
2. Reporting lead variants [gene name](#Genes)
3. Reporting lead variants [rsids](#RSIDs)

### Report
Labels cells with config file, **report** field set to TRUE, enabled by default - (**_showgenes_** = FALSE)
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile, showgenes = FALSE)
```
![report labels](https://github.com/cgrace1978/manhplot/blob/master/images/reportbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/reportbub.pdf "Project Presentation PDF")

[Back to top](#TOP)
### Genes
Labels known reported peak SNPs (novel set to FALSE) from the snplist file with the corresponding gene name, enabled with _**showgenes**_ flag set to TRUE. This overrides reporting of individual cells specified in the config file.
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile, showgenes = TRUE)
```
![genes labels](https://github.com/cgrace1978/manhplot/blob/master/images/genesbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/genesbub.pdf "Project Presentation PDF")

[Back to top](#TOP)
### RSIDs
Labels known reported peak SNPs (novel set to FALSE) from the snplist file with the corresponding rsID, enabled with _**showgenes**_ flag set to TRUE and _**showrsids**_ set to TRUE. This overrides reporting of individual cells specified in the config file.
```
manhplusplot(infile = infile,outfile = "test", configfile = configfile, 
             snpfile = snpfile, showgenes = TRUE, showrsids = TRUE)
```
![rsid labels](https://github.com/cgrace1978/manhplot/blob/master/images/rsidbub.png)
[Link to PDF file](https://www.well.ox.ac.uk/~cgrace/manhplot/rsidbub.pdf "Project Presentation PDF")

[Back to top](#TOP)