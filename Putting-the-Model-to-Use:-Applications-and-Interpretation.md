# Putting the Model to Use: Applications and Interpretation

The PACE-HRH model forecasts are generated from the data in the model input sheets, which are static values. Thus, there is little additional value in running the model if there are not significant changes to the model inputs. The primary value of the UI is that it enables users to simulate the effect of potential changes, using different scenarios to anticipate how they might affect workload. Therefore, it is primarily an exploratory tool to inform planning. This section outlines several potential ways to use the outputs of the PACE-HRH model in annual planning. 

1. Estimating future workload across health post types in different regions.
2. Estimating when future workload will require additional FTEs. 
3. Identifying tasks with the largest increase in associated workload.
4. Estimating impact of coverage targets on anticipated workload.
5. Estimating impact of utilization on FTE requirements.

## Illustrative Use Cases for Model Use

- **Estimating future workload across healthpost types in different regions.** Model outputs will enable managers to estimate how many health worker hours are needed by health post type, and how that number varies by region. Generating forecasts for workload of a specific health post type in a specific region will allow managers to estimate how many staff are needed at each type of health post in each region, based on anticipated time requirements.  
    * The “Clinical Category” view can produce an estimate that reflects the full range of activities that HWs engage in - including non-clinical tasks, training and supervisory tasks, and non-health tasks. This gives a full picture of the number of hours required to meet project needs of the catchment population. 
    * The “Service Category” view produces estimates of only tasks captured in HEP subpackages. This is a subset of tasks that looks primarily at clinical activities and does not include workload associated with tasks such as daily tally sheets, cleaning equipment, stock management, or meetings or trainings. It can be used in conjunction with the clinical category view to disaggregate the clinical tasks by HEP sub-package.

- **Estimating when future workload will require additional FTEs.** The “Cadre FTE” plot takes the estimated workload and distributes it across available staff following the scheme in the “TaskAllocationbyCadre” sheet and the specific number of hours per week and weeks per year that health workers are expected to work, at the specific utilization rate. Thus, this plot can inform when workload growth will become greater than can be absorbed by existing staff. It can prompt advocacy for additional FTEs or efforts to increase utilization of existing staff to meet additional workload requirements. 

- **Identifying tasks with the greatest increase in associated workload.** The model will break down time requirements by different sets of categories, including by service categories (e.g., HEP subpackages). This would enable a manager to see which type of services account for the most clinical time, for example, and which types of tasks are expected to require more time in the future. This could enable a manager to advocate for and plan training to meet the expected need, or alternatively, service areas to prioritize for time-saving innovations.  

- **Estimating impact of increased coverage targets on workload.** Users can specify target coverage rates for tasks for each year of the simulation  in the “CoverageRates” tab of the model input sheet. Coverage targets can be defined individually for each task included in the model, and can be specified for all tasks or a subset of them. Users can view the workload implications of coverage targets by:
    * specifying coverage targets for a set of tasks with a given ramp-up rate over the simulation years,
    * running the model, and
    * comparing estimated workload with the outputs of separate model runs in which different target schedules were set. 

  To use the model this way, users must specify target coverage ramp-up rates in the “CoverageRates” tab, save the model input sheet, then create a copy of the model of the sheet with the comparison scenario and give it a unique name. Users can create as many copies as they like, each with distinct ramp-up scenarios, as long as each model input sheet is saved with a unique title. Users can then open the UI, run each scenario by selecting the input sheet with the given file name, and compare outputs. 

- **Estimating impact of utilization on FTE requirements.** The model’s “utilization” parameter allows users to specify the percentage of the health workers’ time that they are busy with tasks. This is usually no more than 85%, as workers necessarily take breaks and have moments of down-time throughout the day. In scenarios where workers may be waiting for clients to arrive at the health post for significant parts of the day, utilization may be much lower. Users can run the model multiple times to see the impact of different utilization rates on Cadre FTEs. 

  For each different scenario a user wants to explore, the model can be set with the desired utilization level, and users can review the “Cadre FTE” plot to see how minimum FTE count changes. Note, changing the utilization will not change the workload that results because workload reflects the hours of time required to meet the service need. The utilization only affects how much of the workload is distributed to each FTE in the health post. Higher utilization will distribute more hours to each individual; lower utilization will distribute fewer.  


## Output Interpretation

The PACE-HRH UI will generate standard plots to visualize the forecast results. This section provides interpretation guidance for key plots proposed to be generated by the UI: stacked bar charts, individual mini charts, and tile plots. Each can be generated for forecasts where time is grouped by clinical category or service category.

### Interpreting Forecasts by Clinical Category - Stacked Bar Charts

This plot shows the estimated time requirements to provide HEP package services, organized by clinical category. Clinical categories organize clinical services by acute, preventive, or promotive, and this view also includes categories for non-clinical tasks including public health surveillance, supportive tasks (e.g., cleaning equipment, managing supplies, recording data), overhead tasks (meetings, training, and supervision), and non-health tasks.

This view answers the question: **How is HW time distributed across different categories of tasks?** It includes the _full range of tasks that HWs engage in_, including non-clinical tasks and tasks outside the HEP plan.

***Figure 21 - Interpretation of Stacked Bar Forecast by Clinical Category***

<p id="gdcalert22" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image20.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert23">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image20.png "image_tooltip")

### Interpreting Forecasts by Service Category - Stacked Bar Charts

This plot shows the estimated time requirements to provide HEP package services, organized by service category. This excludes the time requirements for supportive, overhead, and non-health activities seen in the visualization by clinical category.

Service categories align with the HEP sub-packages. They include the acute, preventive, and promotive tasks shown in the clinical category visualization, but group these activities instead by HEP sub-package service categories rather than clinical type.

The view answers the question: **Of the clinical tasks HWs engage in, what is the relative workload associated with each category of task?**

This view is equivalent to looking at the sum of the clinical- acute, clinical- preventive, and clinical promotive tasks in the prior view.

***Figure 22 - Interpretation of stacked bar forecast by service category***

<p id="gdcalert23" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image21.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert24">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image21.png "image_tooltip")

### Interpreting Individual Category Plots 

This style of plot can be applied to either forecasts by Clinical Category or Service Category. By plotting each task category individually, the forecasted change in time required for planned service is more clearly seen and it is easier to identify which categories are increasing or decreasing more than others. 

This view helps answer the question: **Which category of tasks is taking the most (or the least) amount of HW time?**

***Figure 23: Interpretation of individual category plots (by service category or clinical category)***  

<p id="gdcalert24" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image22.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert25">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image22.png "image_tooltip")

### Interpreting Cadre Roles Plot 

The Cadre Roles plots takes the total workload (in hrs/wk) and distributes it across the cadres defined for the health post staffing model. The default staffing model in the UI is the model defined in the HEP Optimization Roadmap. Note that this visualization reflects the role differentiation that is recorded in the “TaskAllocationbyCadre” sheet of the model input sheet. It is the total amount of workload associated with the proportion of tasks assigned to each cadre.  
 
***Figure 24: Interpretation of Cadre Roles plot***

<p id="gdcalert25" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image23.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert26">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image23.png "image_tooltip")

### Interpreting “By Cadre FTE”  Plot

The “By Cadre FTE” plot takes the workload forecast and the Task Allocation by Cadre data to distribute the workload across actual FTE equivalents. It specifies the minimum number of each cadre that will be needed to deliver the estimated workload using the specific weeks per year, years per week, and utilization rate set by the user. This is the only plot where you will see the impact of the utilization rate selected in the UI. The higher the utilization rate, the lower the minimum FTE count will be; the lower the utilization rate, the higher the minimum FTE count will be. 

***Figure 25: Interpretation of by Cadre FTE plot***

<p id="gdcalert26" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image24.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert27">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image24.png "image_tooltip")

### Combining Model Outputs with Additional Data to Inform More Diverse Planning Questions

By estimating the number of hours and/or health worker FTEs required to deliver a set of tasks, the model makes it possible to calculate other key values for health resource planning. Additional values that users can calculate, given the availability of additional data, are detailed below. (Note, the model does not calculate these values directly; additional data is required in combination with the outputs of the model, as noted).

- **Gap between current staffing levels and estimated future needs**
  - _Required data:_ current staff allocations at health system level of interest
- **Budget needs**
  - _Required data_: estimate of the cost of supporting 1 HW per year, by cadre of HW and region of work