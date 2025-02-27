# Input Data Description

## Input Data
The data dictionary has a complete list of data that is packaged in the Excel-based model input sheet. (Note, “model input sheet” refers to the Excel workbook containing multiple individual sheets or tabs of input data.) Briefly, the model input sheets include all the data used by the model to run each simulation. These are organized across tabs within the Excel workbook that constitutes the “model input sheet.” Each tab in the Excel file contains one or more of the parameters described above.

## Data Sources
Input data are often sourced from existing population surveys, national statistics bureaus, and health system management records. For example, specific data sources used to populate the model input sheets for the PACE-HRH model for Ethiopia include: 
- population data from Government of Ethiopia Central Statistical Agency Population Projections,
- fertility data from Demographic and Health Surveys,
- mortality data from World Bank World Development Indicators, 
- task values from Ministry of Health Implementation Manual for Optimizing Health Extension Program,
- task starting rates from Demographic and Health Surveys, published peer-reviewed journals, reputable global health databases, MOH expert reviewers, and 
- time for task from the Time and Motion Study on Health Extension Workers and Other Staff of the Health Extension Program in Ethiopia.  

## Data Quality Considerations for the Ethiopia PACE-HRH Model - February 2025

The baseline data for the model reflects significant consideration and research of the Ethiopian context; however, it is not without limitations. Known limitations to baseline data that power the model are summarized below. 
- **Timeliness of DHS data**: The last Demographic and Health Study (DHS) in Ethiopia was completed in 2016. It contains much of the data required to populate the task values for the model, but at the time of this writing is nearly 10 years old. A new DHS will be released in 2025, at which point updates may be possible to many of the task-related data points in the model. 
- **Census data**: The population projections based on the most recent census are sourced from the Government of Ethiopia Central Statistical Agency and used in the model for total population for each region. The last census in Ethiopia was completed in 2007. As such, the data may not represent the current population for regions in Ethiopia. 
- **Regional data for Southwest Ethiopia, South Ethiopia, Central Ethiopia, and Sidama**: These regions were newly formed over the duration of the study period. As such, there is no existing region-specific data to inform task starting rates, fertility rates, and mortality rates in these regions. In cases where data is not available the model defaults to using nationally-defined data.
- **Interpolation to one year age bands**: The model requires population data be formatted into one-year age bands for males and females, while most population data is reported in 5 or 10 year age bands. The data can readily be interpolated to produce 1-year age band estimates, but because some population data use larger intervals for higher ages (e.g., the band of “80+” contains often more than 20 years), the interpolation process can lead to issues with older age bands being over-represented. In this dataset, for example, there is a higher-than-expected number of individuals in “100” and “greater than 100” year age bands. This may lead to an overestimate of time required for tasks that are relevant to the entire population or adult populations. Future iterations may consider further statistical corrections to create more realistic one-year population estimates in high age ranges.
- **Validation of data**: Secondary data was collected from various sources, and values should be confirmed and, over time, updated by subject matter experts at the MoH and RHBs. Specific areas recommended for further review and validation include: 
  - All task value parameters (e.g., starting rates, rate multipliers, annual delta ratios, and number of contacts per annum). 
  - Cadre data to reflect the allocation of each task to specific clinical cadres. 
- **Coverage rates**: The model input sheet can be updated to include targets to reflect the planned coverage of each task over the next 20 years, or however users define the upper time range of the simulation. 
- **Accounting for episodic or poorly documented diseases**: Some diseases are rarely reported or only have surveillance data when there are outbreaks. In these cases, the task parameters may not reflect the true workload for a health worker (e.g., during a scabies outbreak, which may only occur in some regions every few years, there is substantial workload but only during the event). 
 