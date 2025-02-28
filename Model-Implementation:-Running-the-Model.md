# Model Implementation: Running the Model

## Getting Started with Shiny User Interface

The easiest way to use the UI is by downloading a Zip file that contains the UI installation package as well as the desired configuration files. This enables offline use, and will enable users to start using the UI with context-specific data right away. 

The steps below walk through the configuration of the UI and running of the model. 


```
Note: Use on Non-Windows Computer
Currently, the UI only runs on Windows machines. For those using Mac or Linux computers, the model can be run in RStudio. Users must have experience using R and RStudio. See "Getting Started with R" in the Appendices. 
```

### Installing the User Interface with a Zip File

The model and input sheets are packaged as a Zip file for Windows machines. The latest release of the model and UI is available by Zip file in this ***[Google Folder](https://drive.google.com/drive/folders/1q9QBFYlULmJO_6B9dnrb0nikTb0c59uR?usp=sharing)***  in the “1_UI Zip File- Latest Release” folder. This zip file includes everything needed to run the UI. To open the zip fie:

1. Click on the file.
2. Choose “extract all files.”
3. Choose a location on your machine to store the files.
4. Once the extraction is complete, double click the *start_pace_ui.bat* file. This will launch a command window, and a browser window with the UI. 

If you need further guidance downloading and extracting the Zip file please [see this guidance](https://docs.google.com/document/d/1yvHEMq0-rkxhrvgNTegi4y2w3aSkZyLKGn7F7onsK4Q/edit?usp=drive_link).

### Creating Updated Zip Files 

Occasionally, it might be necessary to create a new zip file, for example, when there is a new release of the model software or there are new regional data to add to the Zip for distribution to users. In this case, a superuser can create the Zip file following the steps below.

1. Follow the instructions detailed here [PACE-HRH-UI Batch Script Setup](https://github.com/InstituteforDiseaseModeling/PACE-HRH-UI/blob/main/Setup.md). You must be using a Windows computer, and must be connected to the internet.
2. Once you have followed the instructions, add a folder for each region you want to analyze in the Config folder, and place input sheets for these regions in the relevant folder. Remove default demo input sheets.
3. Zip the entire folder to produce the Zip file that can then be distributed for use

### Navigating the User Interface

The first screen on the UI allows a user to choose a new run, rerun based on previous configuration settings, or view previous runs. As a first-time user, choose “Run new simulation.”

***Figure 1 - Introductory screen for PACE-HRH UI***

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image1.png "image_tooltip")



## Troubleshooting: Understanding Validation Reports and Common Errors
