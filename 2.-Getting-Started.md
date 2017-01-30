### Basic work flow
Implementing a project using GeMS can be accomplished in a series of steps.

1. Install GeMS
2. Create:
    * A directory within the GeMS folder for the project
    * Control files for desired scenarios based on the template
    * Scripts to call GeMS
    * Scripts for basic plots
3. Use raw output to create custom figures for comparison

### Installing GeMS
For now, installing GeMS from the development version on GitHub is the only way to access the code:

    # install.packages("devtools") # installs 'devtools' 
    devtools::install_github("szuwalski/General-MSE")

(Insert reference to vignette and helpfiles eventually here)

After installing GeMS, you have access to the main functions of GeMS:
* GeMS(): Executes a management strategy evaluation for a given control file
* GeMSplot(): Plots the output for a management strategy evaluation for a given control file
* GeMScompare(): Produces plots and table that compare the results for different control files 

