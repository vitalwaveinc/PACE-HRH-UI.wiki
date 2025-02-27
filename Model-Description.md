# Model Description

## Conceptual Framing
PACE-HRH is a statistical model that simulates how workload for health workers will change as population and health needs evolve. Developed by IDM, the PACE-HRH model is a bottom-up, time accounting tool. This means it generates forecasts about workload by estimating the time needed to deliver individual tasks and sums them up to create an aggregated estimate of the total time needed to deliver the package of services reflected in the model.  

The PACE-HRH model uses a series of statistical simulations to generate long-term forecasts of the amount of time required to deliver planned health services. In this case, the tasks in the model are derived from the services defined by the Ethiopia Ministry of Health (MoH) Health Extension Plan (HEP) packages and subpackages, as well as a range of non-clinical tasks such as meetings, trainings, and non-health activities in which health workers engage. 

## Statistical Foundations
The model generates forecasts of the time requirements for HEP activities by using a statistical approach known as Monte Carlo simulation. To create an estimate of time requirements, the model uses a set of input data and adjustable model parameters to simulate what happens to task time requirements as the population grows and disease dynamics shift. 

Briefly, the model uses numerous parameters to calculate a baseline estimate of the time it takes health workers to deliver all the tasks in the service package in their catchment population. To create forward projections, it modifies the baseline time per task by applying annual change rates to the parameters used in the calculation of time per task for the catchment population. The change rates apply to fertility and mortality, which affect the size of the population in the future, as well as the starting rate of the task provided, which may change based on anticipated changes in disease prevalence, practice guidelines, or other trends. These change rates are how the model accounts for changes in the population structure and disease dynamics over time.

Because it is not possible to know precisely how these dynamics will change over time, a Monte Carlo simulation introduces randomness into the way the simulation samples input parameters. Each time the model generates a forecast, it randomly selects a particular parameter value from a defined interval of possible values for the parameters. Randomly sampling values from a distribution of values within a set range accounts for some of the uncertainty in how these parameters will change over time. 

Key parameters that are sampled this way are called stochastic parameters. They include fertility, mortality, starting rates for each task, and the annual change rate associated with fertility, mortality, and each task. Time per task, hours per week, and the optional seasonality data are also stochastic parameters. By running the model many times and averaging the results, the model can produce an estimate of the time required for all tasks in the package with a confidence interval that reflects the uncertainty in how these change over time. This produces more realistic estimates of time requirements to deliver planned services and allows users to explore the implications of changes in one or more of the model parameters.

## Understanding “Tasks” in the PACE-HRH Model and How Workload is Estimated
The core of the model is the task list. A “task” is defined as an activity that occurs in the delivery of health service - in this case, the model includes tasks that were observed as part of a time and motion study in Ethiopia. All tasks have a set of input parameters that must be specified prior to running the model (see Table 2 below). 

**Table 2 - Relevant data points needed for each task included in the PACE-HRH Model**
| Data point required for each task  | Example 1 | Example 2 |
| ------------- | ------------- | ------------ |
| Task name  | Measles vaccination | Treating uncomplicated malaria in children |
| Relevant population | All children aged 1 year | All children aged 1-18 |
| Incidence rate (or starting rate) for each task | 100% | 9.9% |
| Number of contacts with health system | 2 (for full measles vaccination) | 1 |
| Time per contact | 5 minutes | 12 minutes |
| Annual change rate | 1 (rationale: program consistently wants 100% vaccination for children aged 1 year, so there is no change year over year ) | 0.88 (rationale: as malaria preventions efforts are strengthened, cases of malaria are expected to decrease over time) |
| Cadre allocation | 100% by Health Extension Worker (HEW) | 50% by HEW and 50% by Nurse |

Each task (e.g., treating uncomplicated malaria in children) has a relevant population, for example all children aged 1-18). Each task also has an incidence rate in the population, for example 9.9% of children aged 1-18 for uncomplicated malaria. The population and the incidence rate are used to calculate how many people in a given year receive the service (e.g., 100% for tasks that every person in the relevant population should receive, less than 100% for tasks related to conditions only some portion of the relevant population is expected to need).

Once the number of people eligible for the service is calculated, the model calculates how much time it takes to complete the task. The number of people receiving the service are multiplied by the number of contacts within the health system to fully deliver the service. For example, there is only one interaction for treatment for each malaria case, which means there is one contact with the health system. The time for contact is also included for each task, for example fifteen minutes for each treatment interaction. The time per contact is multiplied by the number of contacts for each task to estimate the total workload in a given year per person receiving the service.

For uncomplicated malaria, the expectation is that cases will go down over time as malaria prevention practices are strengthened. This would be represented in an annual change rate of less than one, indicating the prevalence would decrease over time. For another task, such as vaccination, that will continue to be delivered to every eligible person, a change rate of one would be included and 100% of the relevant population would be included in the calculation of workload.

Each task can also be assigned to a specific cadre, in order to calculate the total cadre workload at the end. Coverage rates for each task per can also be included. 

Some tasks are not specific to a population ratio (e.g., training, community engagement, travel, overhead). These are included in the model on a hours per week basis. 

The model also includes additional data on population size, fertility, and mortality that accounts for how the total number of people eligible for each service will change over time, as the population changes. These data are needed for estimating the workload in future years, as population changes and the change rates associated with specific tasks are applied. They are discussed in more detail in the PACE HRH Model Parameters section, below.

## PACE-HRH Model Parameters

The model uses numerous parameters to generate forecasts of future workload.These parameters  represent three different dimensions that influence workload in a health system: 
- parameters relating to **local health system structure and management of workforce**,
- parameters relating to the **local population size, population growth, and overall population health**, 
- parameters relating to the **time period over which the simulation is run and degree of uncertainty** incorporated into the simulation.

Key parameters in each group are summarized below, and fully detailed in the model documentation from IDM [here](https://institutefordiseasemodeling.github.io/PACE-HRH/articles/pacehrh.html#configure-the-model) as well as the “[Preparing the Model Input Sheet](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Appendices#preparing-the-model-input-sheet-for-use-in-r)" section.

### Parameters Related to Local Health System Structure and Management of Workforce

The model includes numerous **parameters that relate to the management of the health workforce** that can be adjusted by the user, including the following.

- **Tasks performed by HWs**: 
  - **Estimated time per task**: this is based on the estimates from the time and motion study as a baseline. The corresponding parameters are **MinsPerContact** and **HoursPerWeek** in the model input sheet.
  - **Starting rate for tasks in the service package**: the model will incorporate the starting rate for each task, which is either a prevalence or incidence percentage of the relevant population, or “all,” meaning all members of the relevant population. For tasks related to treating a disease condition, the starting rate will often mirror the prevalence or incidence in the population. For other tasks, such as vaccination, the starting rate may simply be 100% (or “all”), to indicate that all individuals in the relevant population should receive the task. This is represented as **Starting Rate** in the model input sheet.

- **Number of interactions with the Health Extension Program to complete the service**: This is the number of interactions between the individual and the Health Extension Program that is expected to complete the task. This often follows local health policy or best practices, e.g., the number of visits that should be completed for antenatal care in Ethiopia is 8, so there would be 8 contacts per individual, meaning each pregnant woman should have 8 visits. This is labeled **ContactsperUnit** in the model input sheet.

- **Catchment size**: this represents the population served by a health post in a specific region. It is labeled **BaselinePop** in the model input sheet.

- **Coverage of planned services delivered**: The model generates projections with the assumption that 100% of planned services are delivered by default. This can be adjusted per task. For example, a task can be given a coverage target of 95% over the simulation period, if desired. These values can be set in the **CoverageRate** tab of the model input sheet.

- **Standard working time and utilization for health workers**: Users can set both the number of weeks per year and hours per week that a health worker works in the simulation. In addition, users can set a **MaxUtilization** percentage to reflect the amount of time (of the standard working time per week) a health worker is “busy.” While the maximum value is 1, representing 100% busy, this is commonly set slightly under 1, for example, 0.85, to account for the reality that most workers are not busy every moment of their day. These are documented in the **Scenarios** tab of the model input sheet.

- **Allocation of tasks by cadres of workers**: The model allows time requirements for different tasks to be assigned to different cadres, for example, to accommodate task shifting. This is set in the **TaskAllocationbyCadre** tab of the model input sheet. Changing task allocation by cadre values would enable one to compare forecasts in contexts where different tasks are prioritized by different cadres. For example, in a default scenario where all cadres complete all tasks proportionally, it means that if there is one HEW and one Nurse in a Health Post, the total time for each task would be equally split between the HEW and the Nurse. Alternatively, the **TaskAllocationbyCadre** parameter enables 100% of some tasks to be completed by one cadre or another, such that there is a division of labor between cadres and each worker only completes some of the tasks. This feature may be desirable to see the effect of task-shifting on workload requirements by cadre. 

- **Service Delivery Model**: This refers to the health post type (e.g., Basic, Comprehensive, or Merged), which will affect the tasks completed at the post. This will be set by users in the configuration of each model run, and is documented in the **Scenarios** tab of the model input sheet.

### Parameters Related to Population Size, Growth, and Health

- **Population age structure**: the model requires population age data in one-year intervals - this is often interpolated from population estimates measured in five-year age bands.
- Population **mortality rate** and **fertility rate**: these values are entered in deaths per population and births per woman per age-group, respectively. They play an important role in modulating population growth in the simulated outcomes. They are included in the model input sheet **TotalPop** tab.
- **Starting rate for each task in the population**: this refers to the incidence or prevalence of the task in its relevant population, and is input as a percentage between 0 and 1. For tasks that everyone in the relevant population gets, for example, a routine immunization, that task starting rate would be 1, for 100% of children. For tasks that are only done when someone has a need, for example, treatment for severe malaria, the starting rate would be the incidence rate of the condition in the population. These are set in the model input sheet **Task Values** tab as **StartingRateInPop**.
- **Annual change rates**: the model includes parameters that adjust mortality, fertility, and task starting rates in each out-year of the forecast. Values set at 1.0 will remain unchanged, while those below 1.0 would indicate a reduction in disease burden over time (relative to the baseline value). Values set above 1.0 would indicate an increase in disease burden over time (relative to the baseline values). These are typically sourced from demographic and epidemiologic literature. See [Data Sources](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Input-Data-Description#data-sources) below for more detail. These are set in the model input sheet in the **Task Values** tab in the column labeled **AnnualDeltaRatio**.

**Optional data**
- **Seasonality curves and offsets**: this allows the model to accommodate changes in time required by month, which may be beneficial for understanding seasonal time burdens associated with malaria, pregnancy, diarrhea, and TB. These are set in the model input sheet in the tabs labeled **SeasonalityCurves** and **SeasonalityOffsets**, respectively.

### Parameters Related to How Simulations are Run 

Finally, the model contains multiple parameters that affect how the simulations are run and the uncertainty built into the model, as well as several that toggle other parameters to facilitate debugging and sensitivity testing. 

- **Start Year and End Year**: This determines the time frame over which the simulation is run. The start year is typically near the current year; the end year should not be more than 20 years out. The default settings for the model are to run from 2020 to 2040, so this is not included in the model input sheet, but this can be changed on the user interface. 
- **Change Rate Limits**: Change rate limits put a cap on how much the starting rate can change over the course of the simulation. For example, while fertility may be increasing over time, failing to institute a limit would result in unrestrained population growth over time, and produce unrealistic outcomes far in the future. They are in the model input sheet tab labeled **ChangeRateLimits**.
- **Stochasticity**: This refers to the randomness embedded in the year-over-year change rate in the simulation. The stochasticity can be adjusted to narrow or widen the distribution of values sampled around the parameters with uncertainty (incidence, fertility, mortality, annual change rates for those parameters, and minutes per contact values). Larger values widen the distribution sampled and represent higher uncertainty. These values are set in the model input sheet labeled **StochasticParameters**.

### Troubleshooting Parameters
In addition to the parameters above, the model includes several parameters that help troubleshoot the model. These are included in the Scenarios tab of the model input sheet, but will likely not have to be changed by users.

- **o_PopGrowth**: This is a binary parameter that turns on or off population growth. When on, the population grows at the rate resulting from the fertility and mortality rates. When off, the structure of the population will change, but the total population is normalized to the baseline population every year. This is intended to be used for debugging and sensitivity analysis.
- **o_Fertility_decr**: This is a binary parameter that turns on or off the change rate applied to the fertility rate. When true, the change rate to fertility applies. When false, fertility remains stable at the initial value for the entirety of the simulated timeframe. This is intended to be used for debugging and sensitivity analysis.
- **o_MHIVTB_decr**: This is a binary variable that turns on or off the change rate associated with the incidence rates for malaria, HIV, and TB. When on, incidence rates will decline over time. When off, the rate remains at the level set for the first year. For a task that has an AnnualDeltaRatio of exactly 1.0, this option will not have any effect. This is intended to be used for debugging and sensitivity analysis.
o_ChildDis_decr: Similar to MHIVTB_decr, this binary variable turns on or off the change rate associated with child-related diseases.

A full list of model parameters and where they can be set or changed is in [Appendix 1](https://github.com/vitalwaveinc/PACE-HRH-UI/wiki/Appendices#appendix-1-list-of-model-parameters).
