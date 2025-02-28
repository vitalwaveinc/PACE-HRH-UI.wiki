# Model Implementation: Making Targeted Changes to Model Parameters

The UI makes it possible to configure the model without editing the model input sheet. Several parameters are directly controlled through the UI, several additional parameters can be updated by uploading a specific sheet to the UI, and some parameters can only be adjusted through the underlying model input sheet. See **[Appendix 1 ](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Appendices#appendix-1-list-of-model-parameters)** for a full list of parameters and how they can be set. This section will detail how to make targeted changes in each of these ways. 

## Making Changes Directly through the UI
Changes can be made to six model input parameters directly through the buttons on the UI. Users can directly change the parameters below (these are discussed in more detail in the [Preparing Model Input Sheets](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Model-Implementation:-Preparing-Model-Input-Sheets#model-implementation-preparing-model-input-sheets) section):

- **Start Year:** the first year for which population data will be modeled is 2023.
- **End Year:** default is set to 2040, which will produce estimates for every year up until 2040.
- **Region and Health Post Type (paired):** for example, you might pick “Afar_Comprehensive” from the dropdown menu, which will model an average Comprehensive Health Post workload in Afar
- **Catchment population size:** This is the catchment population for the health post. Larger catchment populations will necessarily require more hours of health worker time because there will be more people who need services.
- **Hours worked per week: ** This can be adjusted to reflect the anticipated standard workweek in the future.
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
4. Upload a new sheet that is configured like the **Total Population **tab - four columns labeled age, male, female, and total. A template of this sheet that can be used for modification is available [here](https://drive.google.com/drive/folders/1_EALFmPg_X2v-8BzEIB0FzLkP3cxWArD?usp=drive_link).
5. Note, the population data **must be in one-year age bands** and disaggregated by sex. You may need to use a separate statistical program to interpolate one-year age bands from your population data if it is compiled, for example, in five or ten year age bands. For this version of the model, one-year age bands were determined through [spline interpolation](https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/splinefun). 


## Making Changes Directly to the Model Input Sheet

Users can change model input parameters directly in the model input sheet that the UI pulls data from. This sheet contains all the tabs discussed in [Preparing the Model Input Sheets for the User Interface](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Model-Implementation:-Preparing-Model-Input-Sheets#preparing-the-model-input-sheets-for-the-user-interface). 

```
User Tip

The model is very sensitive to the format of the sheet. Changing, adding, or removing columns, column names, or any other changes are likely to cause errors. Be very careful while making edits that you do not change names, add or delete spaces, change the case of column labels, or change anything other than the desired values.
```