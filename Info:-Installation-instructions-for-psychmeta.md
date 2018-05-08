To install, you should be able to do one of the following:

# Option 1 - Local clone method (recommended): #
1. Use GitHub to clone the psychmeta repository to your computer.  
2. Personalize the following code to compile the psychmeta package and install its contents:  
    ```
    # Set the working directory to the folder in which you stored the psychmeta clone  
    setwd("")
    ````

1. Create a package project for psychmeta and execute the following to build and install the package:  
    ```
    library(psychmeta)
    library(psychmeta)
    devtools::document("psychmeta")
    system("R CMD build psychmeta")
    system("R CMD check --as-cran psychmeta_X.X.X.tar.gz") # where "X.X.X" represents the current version number
    install.packages("psychmeta_X.X.X.tar.gz", repos = NULL, type="source")
    ```

# Option 2 - download directly from GitHub: #
1. Join the psychmeta repo (send me a request for an invite if I have not already invited you)
1. Get your auth_token from your GitHub user settings.
1. Use devtools to download the repo.
    ```
    library(devtools)
    install_github(repo = "psychmeta/psychmeta")
    ```

# Fire up the package and let's get to work #
    library(psychmeta)
    library(psychmeta)