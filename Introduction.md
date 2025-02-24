# 1. Introduction

## Role of Modeling in HRH Planning
Human resource planning in health systems is both highly challenging and consequential. Determining the workload of providing health services as the population grows, disease dynamics change, and the health system structure evolves is a complex task, and many key variables are rarely known with confidence. However, understanding the anticipated workload is critical to initiating sufficient training, recruitment, and allocation activities to enable the health system to support population health. Modeling approaches allow health system planners to take into account some of the most critical dynamics that influence future workload, explore multiple possible scenarios, and enable proactive planning. The Population-Aware Capacity Estimator for Human Resources for Health (PACE-HRH) model is one such model that has been tailored for the Ethiopian health system context.

## Objectives of PACE-HRH
PACE-HRH is a simulation model that enables human resources for health (HRH) managers to explore future workforce needs. It offers several additional capabilities over other models, for example, allowing for sub-national level forecasts, incorporating statistical uncertainty into forecasts that generate a confidence interval (a range of likely values) for workload estimates, and allowing for workload to be estimated for specific cadres of workers. PACE-HRH enables users to investigate how needs differ across multiple different contexts that exist in a health system. In Ethiopia, for example, the model can forecast capacity for different health post types and explore the impact of programmatic changes, like adjustments to catchment size, health worker (HW) utilization, or task shifting between cadres.

The open-source PACE-HRH model has been utilized in Ethiopia in collaboration with the Ministry of Health, MERQ Consultancy, Vital Wave, and the Institute for Disease Modeling (IDM) (part of the Gates Foundation). Together, the consortium of partners have enhanced the model inputs based on time and motion data collected from across 29 health posts and 127 health workers in Ethiopia in 2023 and 2024. This study supplied ground truth data for the time per task estimates that fuel the PACE-HRH model. The team also updated the task lists, staffing models, and other supporting data to align with the Health Extension Program (HEP) Optimization Roadmap as closely as possible. This ensures the model represents the HEP context using the best available data and expert knowledge. 

## Considerations for Use of PACE-HRH
The outputs from the PACE-HRH model simulations are statistical estimates. The outputs are affected by the accuracy of input data including population estimates, the starting incidence or prevalence rate of the task (which generally follows from the estimated prevalence or incidence of a disease or condition in the population), as well as the anticipated change rates and seasonality data. 

The true power of the model is not in the precise articulation of exact numbers of HWs in specific years, but rather in exploring how HRH workload will grow as the population evolves, and how different service models and catchment sizes may be affected. The model can help identify the tasks that are driving time requirements, and prompt strategic planning around training, staffing, and potential innovations that can better enable the planned workforce to meet health needs.  

The model is a tool to visualize the ways in which the needs of regions differ and support proactive planning to better aide the workforce as the population and health system evolve (e.g., through task allocation by cadres, utilization rates, or the mix of health post types in a region). It is not a precise calculator of the number of HWs that will be needed, but rather an estimate that can strengthen workforce planning by making it easier to anticipate future needs.

## Scope and Audience
This technical documentation and guide supports the adoption, use, and troubleshooting of the PACE-HRH model. It brings together publicly available documentation for the generic PACE-HRH model with detailed guidance based on first-hand experience adapting and using the model in the context of the Ethiopian Health Extension Program. 

This technical documentation is a comprehensive reference to support users in Ethiopia to understand how the PACE-HRH model works, configure and run the model independently using its User Interface, and make targeted changes to model inputs as needed to support analysis of different workforce scenarios.

The documentation and examples here reflect a modified version of the publicly available PACE-HRH model that has been tailored for the Ethiopian context. All content will be available on an updated website that hosts all the model content, documentation, software code, and record of changes. In this case, we are using the GitHub platform with Wiki page for the PACE-HRH model. 

## What Can (and Can’t) the PACE-HRH Model Do? 
Like all models, the PACE-HRH model has a specific purpose, which means it is a good tool for some purposes but not others. The table below summarizes what this specific model is designed to do, as well as what it does not do. Where there are other tools that are better placed than PACE-HRH, they have been noted below.

**Table 1 - Summary capabilities of PACE-HRH model**
| The PACE-HRH Model DOES  | The PACE-HRH Model DOES NOT… |
| ------------- | ------------- |
| … create an estimate of the future workload (in hours per week of health worker time) associated with delivering a specific package of health services  | … inform workforce performance management  |
| … create estimates of future workload at the level of a specific catchment   | …create direct cost estimates related to workforce (though such estimates may be calculated using forecasts and other data)  |
| …create future estimates that are specific to a given region and health post type (e.g., basic, comprehensive, merged)  | …produce real-time measures of workload (at any level)
** the [WISN](https://www.who.int/tools/wisn) tool is designed to help estimate present-day gaps in workforce based on expert standards of ideal workload  |
| …use a statistical simulation to estimate workload growth based on fixed starting values  | ….directly model disease caseload 

(anticipated changes in disease incidence and prevalence are manually set in model inputs )
  |
| …use simple mathematical formulas to model how disease dynamics and population growth will affect workload  | …forecast dynamic changes in disease behavior   |
