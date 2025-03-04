# Appendices

## Appendix 1: List of Model Parameters


<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Context</strong>
   </td>
   <td><strong>How to Change It</strong>
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong>Parameters related to specific tasks</strong>
   </td>
  </tr>
  <tr>
   <td>Time per task
   </td>
   <td>Based on the estimates from the time and motion study as a baseline. Each time per task estimate must be complemented with data regarding the relevant population, number of contacts with the health system, starting rate, rate multiplier, and annual change rate.
   </td>
   <td>Backend model input sheet - “TaskValues_” tab
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong>Parameters based on population and epidemiology of local context</strong>
   </td>
  </tr>
  <tr>
   <td>Population age structure
   </td>
   <td>The model requires population age data in 1-year intervals - this is often interpolated from population estimates measured in 5-year age bands.
   </td>
   <td>Uploaded to UI - “other information” on configuration screen, “Population Pyramid” tab
   </td>
  </tr>
  <tr>
   <td>Catchment size
   </td>
   <td>Represents the population served by health posts in a specific region. Defined as “Baseline Pop” in the PACE-HRH model and determined by MOH.
   </td>
   <td>Directly on UI
   </td>
  </tr>
  <tr>
   <td>Population<strong> </strong>mortality rate and fertility rate
   </td>
   <td>Controls the population growth rate for forward projections. 
   </td>
   <td>Backend model input sheet
   </td>
  </tr>
  <tr>
   <td>Starting rate (incidence/prevalence) of task
   </td>
   <td>The model will incorporate the starting rate  (prevalence/incidence) of tasks in the system. For services that are related to a particular disease or health condition, the task prevalence often changes with the epidemiologic trends observed for that condition.
   </td>
   <td>Backend model input sheet - “TaskValues_” tab
   </td>
  </tr>
  <tr>
   <td>Annual change rate
   </td>
   <td>The model includes change rates for mortality and fertility in addition to the task starting rate noted above. Values set at 1.0 will remain unchanged.
   </td>
   <td>Backend model input sheet - “TaskValues_” tab
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong>Parameters related to health system</strong>
   </td>
  </tr>
  <tr>
   <td>Hours per week and weeks per year the HCWs work
   </td>
   <td>Sets how much time a healthcare worker is assumed to work
   </td>
   <td>Directly on UI
   </td>
  </tr>
  <tr>
   <td>Utilization
   </td>
   <td>Sets the percentage of time (in hours per week) that a healthcare worker is assumed to be “busy”
   </td>
   <td>Directly on UI
   </td>
  </tr>
  <tr>
   <td>Health Post type
   </td>
   <td>Sets task list according to health post models defined in the HEP: Basic, Comprehensive, and Merged. 
   </td>
   <td>Selected as part of region directly on UI
   </td>
  </tr>
  <tr>
   <td>Coverage of planned service
   </td>
   <td>Sets the percent of services needed within the population that is assumed to be met by the health workforce 
   </td>
   <td>Backend model input sheet - “CoverageRates_slowramp” tab
   </td>
  </tr>
  <tr>
   <td>Task Allocation by Cadre
   </td>
   <td>Sets the percentage of each task completed by each cadre of health worker within a health post
   </td>
   <td>Backend model input sheet - “TaskAllocationbyCadre_” tab
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong>Parameters related to simulation structure</strong>
   </td>
  </tr>
  <tr>
   <td>Start and End Year
   </td>
   <td>Sets beginning and end of forecast period
   </td>
   <td>Directly on UI
   </td>
  </tr>
  <tr>
   <td>Stochasticity
   </td>
   <td>Sets level of uncertainty associated with stochastic parameters (mortality, fertility, task incidence, change rates for mortality, fertility, and task incidence, seasonally, time per task, and hours per week)
   </td>
   <td>Backend model input sheet - “Stochastic Parameters” tab
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>o_PopGrowth
   </td>
   <td>Turns on and off population growth to enable sensitivity analysis
   </td>
   <td>Backend model input sheet- “Scenarios” tab
   </td>
  </tr>
  <tr>
   <td>o_Fertility_decr
   </td>
   <td>Turns on and off fertility growth rate for sensitivity analysis
   </td>
   <td>Backend model input sheet- “Scenarios” tab
   </td>
  </tr>
  <tr>
   <td>o_MHIVTB_decr
   </td>
   <td>Turns on and off change rate in HIV, TB, and Malaria for sensitivity analysis
   </td>
   <td>Backend model input sheet- “Scenarios” tab
   </td>
  </tr>
  <tr>
   <td>o_ChildDis_decr
   </td>
   <td>Turns on and off change rate in childhood diseases
   </td>
   <td>Backend model input sheet- “Scenarios” tab
   </td>
  </tr>
</table>


## Appendix 2: Data Dictionary

## Appendix 3: List of Tasks included in Model Input Sheet

## Appendix 4: Getting Started with R Studio

### Preparing the Model Input Sheet for Use in R
