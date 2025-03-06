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

![Intro](https://github.com/vitalwaveinc/PACE-HRH-UI/blob/main/img/Figure1.png)

![Introduction](/img/1.Figure1.png)

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image1.png "image_tooltip")

Clicking on “Run new simulation” will initiate step 1 of the process for generating a model run. 

#### Step 1: Configuration

The UI Configuration includes 6 different fields that can be modified for each scenario. This includes:

**Start Year, End Year, Region, Catchment population, Hours worked per week,** and **Target HRH Utilization,** as depicted below.

***Figure 2: Configuration set-up screen in UI***

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image2.png "image_tooltip")

To run a simulation for a specific region and health post type, select that region and health post type from the dropdown. It will ask you to confirm that you wish to use regional data. Click “Proceed.”

***Figure 3: Region Select field warning on PACE-HRH UI***

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image3.png "image_tooltip")

Once you click “proceed,” the UI configuration screen will update with the default values of the selected sheet. Initially, the default values are from 2020 to 2040, the default region is Tigray_Merged, the catchment size is 2000, the target hours per week are set to 40 hrs/wk and 85% utilization. 

If you change the health post type, the UI will update the default catchment population accordingly. (This may take a few moments, but you will see the values in the Catchment Population field update - the default for Comprehensive is 7,000, for Basic is 4,000, and Merged is 15,000.)

If you wish to make changes from the default values, use the interface to set the desired start and end year for the simulation, along with the appropriate catchment size for the population. If desired, the hours worked per week and target utilization can also be changed. 

```
User Tip

The utilization must be entered as a percentage, not a decimal. So the entry field for 85% utilization should be 85, not 0.85.
```

***Figure 4: Configuration settings on PACE-HRH UI after proceeding with a change in region***

<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image4.png "image_tooltip")

Once all the configurations are set, proceed to Step 2: Input Validation.

#### Step 2: Input Validation

This step will allow you to visualize and check key input parameters to the model including the population's structure, mortality, fertility, and seasonality. In most cases, the appropriate data will have been uploaded by a superuser who manages the Zip file and no changes will be needed.

***Figure 5: Input validation check on PACE-HRH UI***

<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image5.png "image_tooltip")

When you have reviewed to satisfaction, hit the green button to proceed to Step 3.

#### Step 3: Run Simulation

In this step, the simulation can be run. The user can manually set the number of iterations or “runs” in the simulation, or leave the default setting of 100. When set, click the green “Run Simulation” button to start the simulation.

***Figure 6 - Run simulation screen on PACE-HRH UI***

<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image6.png "image_tooltip")

The user interface will generate a log window as the simulation runs. This may take some time. You will see lines of script noting that results are being saved as the simulation finishes. (If you don’t see “saving results…” lines, the model is still running.)

***Figure 7: Model run log updates on PACE-HRH UI***

<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image7.png "image_tooltip")

After the model runs, results will be shown in a series of visualizations as well as available for download as CSV files. Click on “Show/Compare Result” to see the visualization within the UI.

***Figure 8 - Results dashboard on PACE-HRH UI***

<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image8.png "image_tooltip")

There are several different visualizations that the UI will generate automatically, noted in the green text tabs beneath the “Show/Compare Result” button. The visualization below is for the forecast by **clinical category.**

***Figure 9 - Illustrative result showing time forecasts by clinical category in PACE-HRH UI***

<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image9.png "image_tooltip")

Users can explore different output visualizations by clicking across the tabs above the graph. Detailed interpretation guidance for each plot can be found in the [Output Interpretation](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Putting-the-Model-to-Use:-Applications-and-Interpretation#output-interpretation) section. 

***Figure 10 - Options for visualizing results***

<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image10.png "image_tooltip")

To compare different scenarios, simply complete model runs for the scenarios or choice, saving the results each time. The UI will automatically save runs and they will show up in a list at the top of the screen after completing each model run. 

To view the results of two separate runs side-by-side, click the “select” box on the far right of each run you would like to compare, and click “Show/Compare Result” again. This may take some time. The UI will refresh with adjacent plots of the selected simulations. 

If users wish to compare the results of different model runs, simply check the boxes next to the runs to be compared and hit the “Show/Compare Result” button again. 

```
User Tip
Users can only compare results that have the same start and end date for the forecast. If you select runs that have different start and end dates, the UI will only compare the years that overlap in both runs.
```

Below, the UI compares forecasts between Basic and Comprehensive HPs in Afar by Service Category. 

***Figure 11 - Comparing two different model run results***

## Troubleshooting: Understanding Validation Reports and Common Errors

The UI includes a feature that will produce a basic validation report in Step Two of the User Interface. The purpose of this report is to enable the user to more easily see anomalies in the configured data that might cause errors or lead to unrealistic forecast results. 

***Figure 12 - Input validation report***

<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image11.png "image_tooltip")

The **Validation Report** will flag any irregularities in the model input data before actually running the model. It will flag both issues that are out of the expected range and that users may wish to review, but will not cause the model to fail. For example, it may flag that the gender balance in certain age bands may be imbalanced (this can happen for many reasons and is not necessarily a cause for concern, but can be a prompt for users to check the data). If there is an error that will cause model failure, it will generally also be identified at this stage. At the point of packaging the model input sheets into the Zip file, they will be clear of any such failures, but if additional sheets are introduced in the future, the validation report can help identify potential errors. 

The Validation Report includes four sections:

1. Input validation check: checks for input values outside expected ranges.
2. Model requirements check: checks for duplicates.
3. Custom data check: checks for irregularities in custom data uploaded by users, in this case, the seasonality data associated with some tasks in the model.
4. Seasonality Curves: checks that seasonality data sum to 1 for each condition, representing the full disease burden (100%) over the course of the year.

### Input Validation Check

* Input data check: this checks that all of the necessary data is provided for population, seasonality curves, stochastic values, task values and total population. It provides a color-coded response to flag four levels of review: 
    * information only (blue)
    * failure (red)
    * warning (yellow)
    * passes (teal)

The graph shows how many rows on the sheet have each result. 

***Figure 13 - Summary input validation in the validation report***

**Illustrative Input Validation Check Results**

<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image12.png "image_tooltip")

For example, in the results above, the blue color indicates “information only” and indicates that 15 of the change rates associated with population values might need review as they vary from a typical range. 

If users scroll down on the validation report, it will highlight the 15 values with the “information only” result and tell the user what the normal range is. 

***Figure 14 - Illustrative Explanation of Input Validation Results: Change Rate “information only” result***

<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image13.png "image_tooltip")

In this case, the model defines “normal” as +/- 2% of the initial value, meaning change rates are normally between 0.98 and 1.02. In our data set, based on fertility and mortality data from the DHS, the change rates are slightly out of this “normal” range. Given that they are based on Ethiopia-specific data, in this case we are leaving the change rates as the data indicate. 

Similarly, the yellow bar at the bottom highlights that 76 rows of the 101 age-band rows in the Total Pop sheet are outside the expected gender balance ratio. If users scroll down, the validation report includes a table with the specific results generating the warning

***Figure 15 - Illustrative Explanation of Input Validation Results: Gender Imbalance Warning***

<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image14.png "image_tooltip")
 In this case, lower female population is expected in Ethiopia because of high maternal mortality. 

### Model Requirement Check

This portion of the validation report validates that there are no duplicate tasks listed in the model. If there are, this will cause a model failure. This check will inform you where the duplicate task is if one exists. In this case, the requirement check passes.

***Figure 16 - Model requirement check summary in the validation report***

<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image15.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image15.png "image_tooltip")

### Custom Data Check

This portion reviews possible errors in custom data added, for example, seasonality. It will highlight values that vary from global averages. In this case, the seasonality data come from peer-reviewed papers in reputable journals, so in this case we will ignore the possible error flagged.

***Figure 17 - Model requirement check summary in the validation report***

<p id="gdcalert17" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image16.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert18">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image16.png "image_tooltip")

### Seasonality Curve

The validation report also checks the seasonality curves. The seasonality curves represent the proportion of the task observed in each month of the year, so that the sum of the 12 values for each task with seasonality should be 1.0. In this case, all curves sum to 1 and pass the check. If changes need to be made, they should be made on the **<code>SeasonalityCurves</code>** Tab of the model input sheet.

***Figure 18- Seasonality check summary in the validation report***

<p id="gdcalert18" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image17.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert19">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image17.png "image_tooltip")

### Other Common Troubleshooting

**If the UI stalls or turns gray….**

This is not uncommon and just means a process got interrupted. The best course of action is to relaunch the UI by closing out your current window, going back to the folder where you downloaded all the files in the Zip file, and re-running the **<code>start_pace_ui.bat </code>** file.

**If a model run fails….**

Review the reason listed for the failure, for example..._substack out of range_. This typically means one of the parameters on the initial configuration page is outside the valid range. Check that utilization is between 1% and 100%, and that the end year is set to 2040.

If a model fails, you may have to relaunch the UI to configure a new model run. Close the window and re-run the `start_pace_ui.bat`.

**If you aren’t seeing results…**

Be sure to click the gray “Show/Compare Result” button to load the visualizations from the most recently completed model run.

### Managing Model Outputs

Each run of the model will generate a number of comma separated value (CSV) output files. These can be found in the PACE-HRH-UI folder, in the **pace_results** folder. A subfolder for each run will be created, using the name you chose for the run. The CSV files are used to generate the plots, and can also be imported and used for ad hoc analysis in R or Stata. Along with the output CSV files, the input data that was used for the model run is also included in an Excel file named config.xlsx. If you are sharing data to higher levels of the health system, you should include the config.xlsx file that generated the results - it will have the same name that is entered when you run the model in the UI. 

***Figure 19 - Model outputs saved in pace-results folder***

<p id="gdcalert19" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image18.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert20">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image18.png "image_tooltip")
