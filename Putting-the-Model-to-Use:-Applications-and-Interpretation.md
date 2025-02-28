# Putting the Model to Use: Applications and Interpretation

The PACE-HRH model forecasts are generated from the data in the model input sheets, which are static values. Thus, there is little additional value in running the model if there are not significant changes to the model inputs. The primary value of the UI is that it enables users to simulate the effect of potential changes, using different scenarios to anticipate how they might affect workload. Therefore, it is primarily an exploratory tool to inform planning. This section outlines several potential ways to use the outputs of the PACE-HRH model in annual planning. 

1. Estimating future workload across health post types in different regions.
2. Estimating when future workload will require additional FTEs. 
3. Identifying tasks with the largest increase in associated workload.
4. Estimating impact of coverage targets on anticipated workload.
5. Estimating impact of utilization on FTE requirements.

## Illustrative Use Cases for Model Use

* **Estimating future workload across healthpost types in different regions. **Model outputs will enable managers to estimate how many health worker hours are needed by health post type, and how that number varies by region. Generating forecasts for workload of a specific health post type in a specific region will allow managers to estimate how many staff are needed at each type of health post in each region, based on anticipated time requirements.  
    * The “Clinical Category” view can produce an estimate that reflects the full range of activities that HWs engage in - including non-clinical tasks, training and supervisory tasks, and non-health tasks. This gives a full picture of the number of hours required to meet project needs of the catchment population. 
    * The “Service Category” view produces estimates of only tasks captured in HEP subpackages. This is a subset of tasks that looks primarily at clinical activities and does not include workload associated with tasks such as daily tally sheets, cleaning equipment, stock management, or meetings or trainings. It can be used in conjunction with the clinical category view to disaggregate the clinical tasks by HEP sub-package.
* **Estimating when future workload will require additional FTEs. **The “Cadre FTE” plot takes the estimated workload and distributes it across available staff following the scheme in the “TaskAllocationbyCadre” sheet and the specific number of hours per week and weeks per year that health workers are expected to work, at the specific utilization rate. Thus, this plot can inform when workload growth will become greater than can be absorbed by existing staff. It can prompt advocacy for additional FTEs or efforts to increase utilization of existing staff to meet additional workload requirements. 
* **Identifying tasks with the greatest increase in associated workload. **The model will break down time requirements by different sets of categories, including by service categories (e.g., HEP subpackages). This would enable a manager to see which type of services account for the most clinical time, for example, and which types of tasks are expected to require more time in the future. This could enable a manager to advocate for and plan training to meet the expected need, or alternatively, service areas to prioritize for time-saving innovations.  \

* **Estimating impact of increased coverage targets on workload. **Users can specify target coverage rates for tasks for each year of the simulation  in the “CoverageRates” tab of the model input sheet. Coverage targets can be defined individually for each task included in the model, and can be specified for all tasks or a subset of them. Users can view the workload implications of coverage targets by:
    * specifying coverage targets for a set of tasks with a given ramp-up rate over the simulation years,
    * running the model, and
    * comparing estimated workload with the outputs of separate model runs in which different target schedules were set. 

     \
To use the model this way, users must specify target coverage ramp-up rates in the  \
“CoverageRates” tab, save the model input sheet, then create a copy of the model of the sheet with the comparison scenario and give it a unique name. Users can create as many copies as they like, each with distinct ramp-up scenarios, as long as each model input sheet is saved with a unique title. Users can then open the UI, run each scenario by selecting the input sheet with the given file name, and compare outputs. 

* **Estimating impact of utilization on FTE requirements. **The model’s “utilization” parameter allows users to specify the percentage of the health workers’ time that they are busy with tasks. This is usually no more than 85%, as workers necessarily take breaks and have moments of down-time throughout the day. In scenarios where workers may be waiting for clients to arrive at the health post for significant parts of the day, utilization may be much lower. Users can run the model multiple times to see the impact of different utilization rates on Cadre FTEs.  \


    For each different scenario a user wants to explore, the model can be set with the desired utilization level, and users can review the “Cadre FTE” plot to see how minimum FTE count changes. Note, changing the utilization will not change the workload that results because workload reflects the hours of time required to meet the service need. The utilization only affects how much of the workload is distributed to each FTE in the health post. Higher utilization will distribute more hours to each individual; lower utilization will distribute fewer.  


## Output Interpretation