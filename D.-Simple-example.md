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

