# Model Implementation: Making Targeted Changes to Model Parameters

The UI makes it possible to configure the model without editing the model input sheet. Several parameters are directly controlled through the UI, several additional parameters can be updated by uploading a specific sheet to the UI, and some parameters can only be adjusted through the underlying model input sheet. See **[Appendix 1 ](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Appendices#appendix-1-list-of-model-parameters)** for a full list of parameters and how they can be set. This section will detail how to make targeted changes in each of these ways. 

## Making Changes Directly through the UI
Changes can be made to six model input parameters directly through the buttons on the UI. Users can directly change the parameters below (these are discussed in more detail in the [Preparing Model Input Sheets](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Model-Implementation:-Preparing-Model-Input-Sheets#model-implementation-preparing-model-input-sheets) section):

- **Start Year:** the first year for which population data will be modeled is 2023.
- **End Year:** default is set to 2040, which will produce estimates for every year up until 2040.
- **Region and Health Post Type (paired):** for example, you might pick “Afar_Comprehensive” from the dropdown menu, which will model an average Comprehensive Health Post workload in Afar
- **Catchment population size:** This is the catchment population for the health post. Larger catchment populations will necessarily require more hours of health worker time because there will be more people who need services.
- **Hours worked per week:** This can be adjusted to reflect the anticipated standard workweek in the future.
- **Target HRH Utilization:** The default is set at 85% and can be adjusted downward to reflect a higher proportion of unproductive time. It can also be adjusted upwards, but best practice is that 85% is the upper limit of productivity and more than that is likely not realistic.

_**When you might want to update:**_ These parameters specify what workload will be forecasted - the region, the health post type, and catchment size – over what period. You will likely change these to compare workload in health posts in different regions, or between health post types in the same region, for example. These are likely to be changed often for users to compare workload across geographic populations and health post types.  

_**Where to update:**_ These are configured on the first screen of the UI and can be changed as desired each time the model is run.


## Making Changes by Uploading Single Sheets through the UI
The UI allows users to upload new population values without having to leave the UI interface. 

### Updating population values

***When you might want to update:*** More recent population data has become available for your region.

***Where to update:***
1. Navigate to the Configuration Setup page of the UI. 
2. On the bottom of the page, click on the button labeled “Other Inputs (Optional)". 
3. Click on “population data.”
4. Upload a new sheet that is configured like the **Total Population** tab - four columns labeled age, male, female, and total. A template of this sheet that can be used for modification is available [here](https://drive.google.com/drive/folders/1_EALFmPg_X2v-8BzEIB0FzLkP3cxWArD?usp=drive_link).
5. Note, the population data **must be in one-year age bands** and disaggregated by sex. You may need to use a separate statistical program to interpolate one-year age bands from your population data if it is compiled, for example, in five or ten year age bands. For this version of the model, one-year age bands were determined through [spline interpolation](https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/splinefun). 


## Making Changes Directly to the Model Input Sheet

Users can change model input parameters directly in the model input sheet that the UI pulls data from. This sheet contains all the tabs discussed in [Preparing the Model Input Sheets for the User Interface](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Model-Implementation:-Preparing-Model-Input-Sheets#preparing-the-model-input-sheets-for-the-user-interface). 


```
User Tip

The model is very sensitive to the format of the sheet. Changing, adding, or removing columns, column names, or any other changes are likely to cause errors. Be very careful while making edits that you do not change names, add or delete spaces, change the case of column labels, or change anything other than the desired values.
```


In most cases, we anticipate users will use this method to make changes to the **TaskValues** tab only. To do so, users will open the PACE-HRH-UI folder downloaded on their computer from the Zip file. Users should navigate to the “**Config”** folder, then “**region”** folder, then select the region they want to modify and open the Excel sheet within that folder, as shown in the screenshots below. 

***Figure 20- Model input sheets in config folder of UI***

<p id="gdcalert21" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image19.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert22">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image19.png "image_tooltip")

### Updating time per task values

_**When you might want to update:**_ Updated or more specific time and motion data is available for one or more tasks. You can update times for specific tasks without having to change the time for every task.

_**Where to update:**_

1. Navigate to the Config folder, then Region folder, then select the region you wish to change and open the Excel spreadsheet within. 
2. Navigate to the tab that starts with “**Task Values**.”
3. You can make targeted changes to the time per task in the **MinsPerContact** or **HoursPerWeek** column of the sheet in the row corresponding to the task you want to update. (Note, only populate one or the other of those columns). 

### Updating information about who should receive which tasks 
*(e.g., relevant population, starting rate, rate multiplier, number of contacts per unit, number of annual contacts, and/or change rates)* 

_**When you might want to update:**_ Updated guidelines or epidemiologic data practices have emerged suggesting a change to who and/or how often tasks should be delivered. This information is captured in the Task Values sheet, in the columns for relevant population, starting rate for a task, rate multiplier, number of contacts per unit, number of annual contacts, or the anticipated annual change rate for the task.

For example, new clinical guidelines might expand the relevant population for a screening task - in which case you might want to edit the relevant population. Alternatively, new data may suggest a greater or smaller than expected change in prevalence of a specific condition, which might cause you to want to update the change rate associated with tasks that treat that condition. 

_**Where to update:**_
- Navigate to the Config folder, then Region folder, then select the region you wish to change and open the Excel spreadsheet within. 
- Navigate to the tab that starts with “**Task Values**.”
- You can make targeted changes in any of the columns associated with the task, including the **Relevant Population, StartingRateInPop, Rate Multiplier, NumContactsPerUnit, NumContactsAnnual, or AnnualDeltaRatio** columns.
- Hit “save” in the same location (the “region” folder  file of the config folder for the UI) when you are done and close the sheet. 

### Adding new tasks to the model input sheet

_**When you might want to update:**_ New tasks have been identified by users or added to the HEP plan.

_**Where to update:**_
- Navigate to the Config folder, then Region folder, then select the region you wish to change and open the Excel spreadsheet within. 
- Navigate to the tab that starts with “**Task Values**.”
- To add a task, you must add a row with a unique task name, and fill out all of the corresponding columns in that row. Note, this means **you will need to identify a new unique indicator name for the task**, define the **relevant population** for the task, its **designation as a clinical or nonclinical task**, as well as **the appropriate service or clinical category**, the **starting rate** in the population, any anticipated **annual change rate**, the **number of contacts per unit**, and **the time per task**. 
- The new task must also be added to the **CadreRoles** tab as well.
- Save the model input sheet in the “region” folder file of the config folder for the UI.

### Removing tasks from the model

_**When you might want to update:**_ HPs in the region of interest do not offer some of the tasks that other regions do.

_**Where to update:**_
- Navigate to the Config folder, then Region folder, then select the region you wish to change and open the Excel spreadsheet within. 
- Navigate to the tab that starts with “**Task Values**.”
- To remove a task, it is best **not** to delete the entire row in case you ever want to add the task back. Instead, simply remove the value from the **MinsPerContact** or **HoursPerWeek** column of the task row. The cell will fill with a #NA to indicate there is no time value specified for the task. This will effectively remove it from the model simulation.  
- Hit “save” in the same location (the “region” folder  file of the config folder for the UI) and close the sheet.


### Other changes users can make in the underlying model input sheet 

There are several additional changes that can be made in the model input sheet, summarized below

***Table 3: Other changes that can be made in model input sheet***

| **Parameter Category (Tab)** | **Potential Scenario for Updating** |
| ----- | ----- |
<table>
  <tr>
   <td>Parameter Category
<p>
(Tab)
   </td>
   <td>Potential Scenario for Updating
   </td>
  </tr>
  <tr>
   <td>Stochastic Parameters
<p>
(Stochastic Parameters)
   </td>
   <td>Users want to add more or less uncertainty to workload forecasts
   </td>
  </tr>
  <tr>
   <td>Mortality and Fertility Rates
<p>
(PopValues)
   </td>
   <td>Significantly better sub-national mortality and fertility data becomes available
   </td>
  </tr>
  <tr>
   <td>Coverage Rates
<p>
(CoverageRages_slowramp)
   </td>
   <td>Users want to explore workload requirements as coverage rates for a particular set of tasks gradually increases to a higher coverage rate over the forecast period
   </td>
  </tr>
  <tr>
   <td>Task Allocation by Cadre
<p>
(TaskAllocationbyCadre_xxxx)
   </td>
   <td>The MOH wants to explore potential effects of a task shifting plan on workload requirements for specific cadres of workers
   </td>
  </tr>
</table>


