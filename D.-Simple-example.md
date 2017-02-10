GeMS can be implemented in as little as 9 lines of code after specifying the control file.  We will now walk through a simple example, the output from the code, and plots produced.

```
    source("C:/GeMS/General_MSE_helpers.R") 
    source("C:/GeMS/General_MSE_main.R") 
    CurDir<-"C:/GeMS/Cod_1_Production/" 
    setwd(CurDir) 
    CreateFolderNameList<-c("Cod_Base_CTL","Cod_LowProd_CTL")

    for(x in 1:length(CreateFolderNameList))
    {
     Inout  <-ReadCTLfile(paste(CurDir,CreateFolderNameList[x],".csv",sep=""))
     GeMS(out=Inout,CreateFolderName=CreateFolderNameList[x])
     ProductionModelOutput(CreateFolderNameList[x])
    }
```

The first necessary step is to source the two files that hold the functions used in GeMS. These should point to the directory in which you have forked GeMS.

```
    source("C:/GeMS/General_MSE_helpers.R") 
    source("C:/GeMS/General_MSE_main.R") 
```
Secondly, a directory should be created in which the completed control file(s) is placed.  That directory should be specified as "CurDir" below and set as the working directory. The names of control files within that director should then be designated as "CreateFolderNameList".

```
    CurDir<-"C:/GeMS/Cod_1_Production/" 
    setwd(CurDir) 
    CreateFolderNameList<-c("Cod_Base_CTL","Cod_LowProd_CTL")

```
Finally, a loop is set up to read in each control file and execute GeMS. Depending on the assessment method selected, a different output function may be used. In this example, the production model is used and "ProductionModelOutput()" is used to produce figures that will be placed in a folder named 'plots' in CurDir.

```
    for(x in 1:length(CreateFolderNameList))
    {
     Inout  <-ReadCTLfile(paste(CurDir,CreateFolderNameList[x],".csv",sep=""))
     GeMS(out=Inout,CreateFolderName=CreateFolderNameList[x])
     ProductionModelOutput(CreateFolderNameList[x])
    }
```

In the process of running this code, folders will be created in 'CurDir' to house the results for each control file and a single folder will be created to hold selected plots.  Raw output for each scenario will be placed within the folders named for a given control file.  The format of this output changes depending upon the type of assessment method used. Production models have a single .csv that holds true and estimated values for quantities like biomass, reference points, and recommended catches.  Age-structured assessments would have many more files and folders
![](https://github.com/szuwalski/General-MSE/blob/master/Wiki/MSE%20figure.png)


What different sorts of output are there?


