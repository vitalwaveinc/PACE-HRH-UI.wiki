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

Available at this link: [EXTERNAL Ethiopia HEP HRH Modeling Project: Summary Level Data Dictionary (working version)](https://docs.google.com/spreadsheets/d/1CBfp0cK4VGFJDeyl5_B_081K9l4KbDy3qJ3_ZN0p9ns/edit?usp=sharing)

## Appendix 3: List of Tasks included in Model Input Sheet

<table>
  <tr>
   <td><strong>Task Name</strong>
   </td>
   <td><strong>HEP Sub-Package Category (if assigned)</strong>
   </td>
  </tr>
  <tr>
   <td>ANC visits
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>Normal labor management
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>Pre-referral/referral for labor complications
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>PNC visits
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>Pre-referral/referral for post-natal complications
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>MPDSR
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>ID fistula and prolapse
   </td>
   <td>MNH
   </td>
  </tr>
  <tr>
   <td>Pneumonia (ARI)
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Diarrhea
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Parasites
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Fever, excluding diarrhea and ARI
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Well child check & growth monitoring
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Treat severe acute malnutrition
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Treat moderate acute malnutrition
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Paediatric palliative care
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>Paediatric Social services
   </td>
   <td>Child health
   </td>
  </tr>
  <tr>
   <td>FP consult first time
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>FP consult postpartum
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>FP consult switch
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Provision of short acting contraceptives
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Insertion of implants
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Removal of implants
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Insertion of IUCD
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Removal of IUCD
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Post-abortion care
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Education on menstruation
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Treatment of menstrual problems
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>HPV vaccination
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Education about GBV
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Community dialogue about GBV
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>GBV care
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>SRH counseling for men
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Abortion care & referral
   </td>
   <td>FPAYH
   </td>
  </tr>
  <tr>
   <td>Mobilization & promotion of EPI
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>RI 1st year
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>RI 2nd year
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>SIAs
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>Management of vaccine adverse effects
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>VPD surveillance
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>VPD outbreak response
   </td>
   <td>EPI
   </td>
  </tr>
  <tr>
   <td>Promote breast feeding
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>Treat malnourished mothers
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>Promote iodized salt & fortified food
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>Promote gender equity & empowerment
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>Deworming & VitA
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>Acute malnutrition
   </td>
   <td>Nutrition
   </td>
  </tr>
  <tr>
   <td>HIV voluntary counseling & testing
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>HIV provider-initiated testing and counseling
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>HIV linkages
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>STI management, women
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>STI management, men
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>ART refilling/adherence
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>Post-exposure prophylaxis
   </td>
   <td>HIV/AIDS & STI
   </td>
  </tr>
  <tr>
   <td>Uncomplicated malaria in adults
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Uncomplicated malaria in children
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Severe malaria in adults
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Severe malaria in children
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Distribution of LLINs
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Participate in IRS
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>Malaria surveillance
   </td>
   <td>Malaria
   </td>
  </tr>
  <tr>
   <td>TB Follow-up and linkage for positives
   </td>
   <td>TB & leprosy
   </td>
  </tr>
  <tr>
   <td>TB Testing
   </td>
   <td>TB & leprosy
   </td>
  </tr>
  <tr>
   <td>Treatment (DOT)
   </td>
   <td>TB & leprosy
   </td>
  </tr>
  <tr>
   <td>Lifestyle counseling
   </td>
   <td>Major NCDs
   </td>
  </tr>
  <tr>
   <td>Promotion/campaign
   </td>
   <td>Major NCDs
   </td>
  </tr>
  <tr>
   <td>Screening and linkage of major NCDs
   </td>
   <td>Major NCDs
   </td>
  </tr>
  <tr>
   <td>Awareness creation on mental health
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Identify & link to care, ages 18-30
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Identify & link to care, ages 31-44
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Identify & link to care, ages 45-54
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Identify & link to care, ages 55-64
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Identify & link to care, ages 65+
   </td>
   <td>Mental health
   </td>
  </tr>
  <tr>
   <td>Awareness & screening for cataracts
   </td>
   <td>NCDs
   </td>
  </tr>
  <tr>
   <td>School screenings for vision impairment
   </td>
   <td>NCDs
   </td>
  </tr>
  <tr>
   <td>Awareness & screening for glaucoma
   </td>
   <td>NCDs
   </td>
  </tr>
  <tr>
   <td>Common eye infection treatment
   </td>
   <td>NCDs
   </td>
  </tr>
  <tr>
   <td>Provide basic first aid
   </td>
   <td>First aid
   </td>
  </tr>
  <tr>
   <td>Wound management
   </td>
   <td>First aid
   </td>
  </tr>
  <tr>
   <td>Dx, emergency response zoonotic diseases
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Surveillance for NTDs
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>LF screening & referral
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>LF MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>LF behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Oncho MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Oncho behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Trachoma behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Dx & treat trachoma
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Trachomatous trichiasis surgery
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Trachoma MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Schisto behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Snail control
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Schisto MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>STH behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>STH MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Scabies MDA
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Dx & treat scabies
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>GW vector control
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Dx and refer GW
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>GW behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>GW surveillance
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Podo behavior change
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Identify & refer infectious lymphoedema
   </td>
   <td>NTD
   </td>
  </tr>
  <tr>
   <td>Assorted adult outpatient
   </td>
   <td>Other outpatient services
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>HEP service delivery outside of the health post</strong>
   </td>
  </tr>
  <tr>
   <td>Travel
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Non-health
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Promote healthy housing
   </td>
   <td>Healthy housing
   </td>
  </tr>
  <tr>
   <td>Promote appropriate personal hygiene practice
   </td>
   <td>Personal hygiene
   </td>
  </tr>
  <tr>
   <td>Promote proper water management at the household level as per the water safety plan
   </td>
   <td>Waste management
   </td>
  </tr>
  <tr>
   <td>Conduct water quality sanitary surveillance
   </td>
   <td>Waste management
   </td>
  </tr>
  <tr>
   <td>Promote and participate on source-based protection of water supply activities
   </td>
   <td>Waste management
   </td>
  </tr>
  <tr>
   <td>Promote household water treatment options (boiling, chlorination, solar
<p>
disinfection, etc.)
   </td>
   <td>Waste management
   </td>
  </tr>
  <tr>
   <td>Promote proper latrine construction & use, and proper use of liquid and solid waste disposal mechanisms
   </td>
   <td>Healthy housing
   </td>
  </tr>
  <tr>
   <td>Promote construction of communal latrines
   </td>
   <td>Healthy housing
   </td>
  </tr>
  <tr>
   <td>Promote Institutional health
   </td>
   <td>Institutional hygiene
   </td>
  </tr>
  <tr>
   <td>Education regarding nutrition
   </td>
   <td>Health Education
   </td>
  </tr>
  <tr>
   <td>Education on complementary feeding
   </td>
   <td>Health Education
   </td>
  </tr>
  <tr>
   <td>Conduct home visits, outreaches, community and institutional visits to promote healthy practices
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td>Distribute and use targeted SBCC materials
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td>Improve awareness through education and demonstration
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td>Conduct community mobilizations with different community structures
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td>Conduct community dialogue on HTP and other health related problems
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td>Promote testimonials of HTP and other health related problems
   </td>
   <td>HPC
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>Non-Clinical Promotive Tasks</strong>
   </td>
  </tr>
  <tr>
   <td>WDA leaders
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>One-to-five network leaders
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Meeting or training other community structures or volunteers
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Meeting or training village health leaders
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>Supportive Tasks</strong>
   </td>
  </tr>
  <tr>
   <td>Promotion of CBHI membership
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>CBHI membership fee collection
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Promote community score card
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Updating family folders
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Data entry to electronic information system
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Compiling daily activity tally sheets
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Compiling a monthly report
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Compiling other reports to catchment HC or WoHO
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Compiling other reports to other sectors
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Others (specify) - Compiling records and reports
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Data entry from electronic to paper information system
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Cleaning health post and preparing workstation
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Cleaning, disinfecting, sterilizing equipment
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Managing cold-chain equipment including temperature monitoring
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Sorting drugs and medical supplies
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Collecting drugs and other medical supplies from HC/WoHO
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Updating stock records
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Others (specify) - Managing health post
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Mobilizing resources for maternity waiting homes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Mobilizing ambulance services
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Others(specify) - Health-related activities - Non_HEP
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Overhead
   </td>
   <td>
   </td>
  </tr>
</table>

## Appendix 4: Getting Started with R Studio

### Preparing the Model Input Sheet for Use in R
