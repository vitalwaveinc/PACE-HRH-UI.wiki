# Future Improvements

Through the course of this project, the project team has identified additional capabilities and improvements that would be desirable in future versions of the model and as stronger data becomes available. While outside the scope of the current project, the activities below serve as a roadmap for future developers and users of PACE-HRH.

## PACE-HRH Model

* **Improve accounting for tasks that do not have an intuitive starting rate or relevant population.** 
    * Build in a way to indicate change rate associated with tasks measured in hours per week that won’t necessarily be proportional to population (i.e., not having to define a relevant population and starting rate).
* **Consider methods that would enable the model to incorporate health shocks**.
    * Choose a small set of anticipatable shocks in Ethiopia, for example, famine or malaria, and develop a “package” of tasks and associate workload that could be integrated into the model as an add-on to workload from the routine task list.  
* **Consider various “optimize” functions.**
    * Enable users to derive an optimal task allocation by cadre for a given workload, rather than having the workload as a function of task allocation.
    * Enable users to derive a target coverage rate given additional hours of workload, rather than defining coverage rates independently.

## Input Data

* Periodically re-validate starting rates and change rates with SMEs as more regional and national data estimates are available.
* Include woreda level population and/or task starting rate and change data if/when available to customize forecast results to woreda level. 
* Consider updating data with values from the 2024 DHS (e.g., fertility rates, mortality rates, disease starting rates, disease change rates) if it is available. This is a substantial update that will provide more recent data for the model when it becomes available.

## User Interface

* Develop a long-term productization plan for the UI with intended users. This version of the UI has a limited number of features and may need additional development to better meet needs of priority use cases.
* Once the deployment model is decided upon, update and maintain a product roadmap. 

**Potential additional features:**
* Decide on packaging as either web app or standalone solution.
* Allow upload of a new sheet for cadre allocation (or paired cadre roles and task allocation by cadre).
* Incorporate an additional coveragerate_slowramp tab for advanced users to allow comparison of two different trajectories for reaching 100% coverage. 
* Resolve plotly/gg plot integration to enable better visualizations in Shiny. Add on additional screens to UI after visualizing results to allow use of forecast results with other data. For example, an additional screen could allow users to  enter current staff allocation to calculate the gap between present day and forecasted need. Another screen could allow users to add estimates of cost per worker to estimate total cost of the forecasted workload; or add functions to aggregate the workload forecast from model runs of different regions to get a national or multi-region estimate.
* A collection of potential improvements informed by the user story exercise conducted in 2023 is [here](https://docs.google.com/spreadsheets/d/1OfF3WJ1938JS3W8mJN5YJst6FyDdTSx5/edit?usp=sharing&ouid=112736998934072342432&rtpof=true&sd=true), and could be developed into a product roadmap if further product development is desired.

