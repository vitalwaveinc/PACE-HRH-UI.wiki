# Model Implementation: Preparing Model Input Sheets

There are several ways to configure and use the PACE-HRH model. The model originally consisted of Excel-based model input sheets and a modeling script run in R. During the initial testing of the model with data from the Time and Motion Study, Vital Wave worked in R to run the script and make custom visualizations. This approach gives the user a high degree of control over model outputs. However, this is not necessary for most users, and may not be possible for users without familiarity with R and consistent connectivity. To ease the use of the PACE-HRH model, make it more intuitive to set up and compare different scenarios, and enable offline use, IDM developed a User Interface (UI) for the model using RShiny, a low-code platform for developing applications. This UI was subsequently augmented by Vital Wave based on user feedback from the MoH and MERQ. The UI limits the need to edit the underlying model input sheet in Excel for simple scenario comparisons.

This section prioritizes implementing the model through its UI. As would be the case for use in R, the model input data is organized in Excel-based model input sheets, and is what is described below. The baseline model input sheets for Ethiopia have been constructed by Vital Wave. Each section of the model input sheet is described below for reference. 

In cases where users wish to use R, additional documentation can be found in [Appendix 4](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Appendices#appendix-4-getting-started-with-r-studio)

## Preparing the Model Input Sheets for the User Interface

The model input sheet that contains all of the input data to run the model is an Excel file (note: it does not work in Google Sheets or OpenOffice). A demo version of this file is available on IDM’s PACE-HRH GitHub page. Vital Wave has updated this file based on ground truthed and validated data from Ethiopia and it is available on this GitHub page, however, the basic structure of the model input sheet and parameter definitions are the same. 

To run the model in either R or the UI, using the modifications made by Vital Wave to bring in the updated time per task data and task list based will not require changes to the model input sheet. The documentation below describes the parameters. This [data validation sheet](https://docs.google.com/spreadsheets/d/1UuVLPSqvxrJ57TJjrd3vwoeEiuNNavqU0hO_2HxqtP0/edit?usp=sharing) documents the data source for each parameter in the Ethiopia-specific version of the model input sheet.

The generic PACE-HRH GitHub [documentation page](https://institutefordiseasemodeling.github.io/PACE-HRH/articles/pacehrh.html#configure-the-model) defines all parameters in the model in the order they appear in the worksheets of the Excel-file. The text is reproduced below, with additional notes from the ground-truthing exercises completed by MERQ and Vital Wave in 2023 and 2024. 

Each tab in the model input sheet contains numerous parameters related to the tab name. The descriptions below are organized by tab, with the parameters included within each tab described below.

_Much of the content is also available on the IDM GitHub page for PACE-HRH. The text below includes additional details based on Vital Wave’s experience adapting the model and modifications made in adapting the input sheet for the user interface. The original documentation [can be found at this link](https://institutefordiseasemodeling.github.io/PACE-HRH/articles/pacehrh.html): https://institutefordiseasemodeling.github.io/PACE-HRH/articles/pacehrh.html)._


