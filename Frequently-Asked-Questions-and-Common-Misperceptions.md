# Frequently Asked Questions and Common Misperceptions

**How important is population data to the model?**

The model is highly sensitive to population data, fertility rate, and mortality rates. The “population-aware” element of the model highlights that anticipating the needs associated with population growth is a key capability of the model. As such, changes to these values can significantly affect the outcome given that time required to deliver tasks is tightly linked to the number of people who require each task to be completed. Users should be comfortable with the source of this data as it is the strongest driver of overall time requirements. See the [data dictionary](https://github.com/vitalwaveinc/PACE-HRH-UI/blob/main/img/EXTERNAL%20Ethiopia%20HEP%20HRH%20Modeling%20Project_%20Summary%20Level%20Data%20Dictionary.xlsx) for a description of the source data included in this version of the model. 

**Where does data about time per task come from? How does it account for the fact that some health workers will do tasks faster than others?**

The model uses baseline time requirements sourced from a Time and Motion Study conducted in  2023-2024. This is the best known source of time per task in Ethiopia. To generate the forecasted workload, the model uses the **median time value** of all the times the task was observed during the Time and Motion Study as the baseline estimate of how long it takes to complete a task. Using the median makes it less sensitive to particularly fast or slow workers. The model does not assume that the time per task changes in a particular way throughout the forecasted period, e.g., that over time HWs will be able to perform a task faster. The model does simulate future workload using a range of values for time per task following the sampling procedure described above, as both “minutes per contact” and “hours per week” are stochastic parameters for the model. 


**How does the model account for changing disease dynamics?**

The model uses an annual change rate assigned to each task. The change rate is the mechanism that accounts for growth or attenuation in the prevalence or incidence of the task over time (e.g., as the HIV epidemic is further controlled, the incidence of tasks related to HIV testing may lessen over time). The model uses linear annual change rates to simulate this evolution of disease incidence. The rate of change is constant over the forecast period. The model does not forecast what will happen with disease prevalence, rather, the user determines the annual change rates for tasks that may be associated with disease prevalence.

**How do I know what tasks are actually included in the workload forecast?**

The model only accounts for tasks that are in the current task list. This can be seen in the tab on the model input sheet that starts with “TaskValues.” If there is a new set of tasks, for example, related to outbreak response, those will not be accounted for in model forecasts unless they are manually added to the model input sheet. 

**How does the model account for different cadres of workers doing the same task?**

The time per task data reflects the median time taken to deliver the task, across all the health workers who were observed in the Time and Motion Study conducted in  2023-2024. Thus, there is only one time value per task (the same task does not have one value if delivered by an extension worker and another if delivered by a registered nurse). 

However, the model does allow users to specify the proportion of a task that is delivered by specific cadres of workers, such that workload for different cadres may be estimated. For example, if 80% of vaccinations are done by health extension workers and 20% by nurses, the time required for provision of vaccinations would be allocated across cadres accordingly.

**How does the model handle the issue of service coverage?**

The model includes a parameter that allows users to set the percentage of the population that is covered by the task. The default is that coverage is assumed to be 100%, meaning that the forecasted workload reflects the time it would take to achieve 100% coverage of the relevant population for each task. If users want to see workload in scenarios where coverage begins at less than 100% and works up to 100% coverage over time, those changes can be made in the model input sheet.

**How does the model enable comparison between different scenarios?**

Each model “run” requires the user to set the parameters above, at minimum setting the region and Health Post type. These are the guiding parameters for the “scenario” that determine which set of data to use for population structure, catchment size, task list, and regional data including disease starting rates and seasonality. To compare different scenarios, simply complete model runs for the chosen scenarios, saving the results each time. Other parameters above can also be changed as desired to explore the effects of other changes, such as with HEW utilization or task allocation.
