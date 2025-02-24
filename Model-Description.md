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

| First Header  | Second Header | Third Header |
| ------------- | ------------- | ------------ |
| Content Cell  | Content Cell  | Content Cell |
| Content Cell  | Content Cell  | Content Cell |

