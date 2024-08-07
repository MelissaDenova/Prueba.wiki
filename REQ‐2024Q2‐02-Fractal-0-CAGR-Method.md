## 1. GENERAL DETAILS OF THE REQUIREMENT
|ID Need:  |REQ-2024Q2-02|
|------------------------- |-------------------|
|Classification |Research|
|Requester |Luis Cárdenas|
|Requester area |Research |
|Name of the requirement |Fractal 0 Método CAGR |
|Date of request |May 28, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LIST OF FUNCTIONAL REQUIREMENTS
| ID Request | Request | Acceptance criteria |Associated BR|
|:----------:|---------|---------------------|:------------:|
|FR1|<p align="justify"> A CAGR-based model needs to be developed to rank investment strategies by historical performance in order to identify long-term trends and short-term seasonal changes. |<p align="justify"> Since it is required to rank investment strategies, the best performing strategies should be obtained when calculating cumulative CAGR and Rolling. |BR1, BR2, BR3, BR4, BR5, BR6|

## 3. PRECONDITIONS
|ID PC |Preconditions|
|-----|-----------|
| PC1 |The analyzed data will be open to any time series required.|
|PC2| A T2 delay is considered.|
|PC3| Scalability was not assumed, i.e. the capacity of the strategy was not considered.|
|PC4| No broker fees were considered.|

## 4. BUSINESS RULES
### RN01  

<p align="justify"> Starting from the time series to be analyzed, 2 rankings should be made using the CAGR variable: 
<p> align="justify"> 1. Cumulative CAGR: All data available so far should be considered. </p>
<p> align="justify"> 2. CAGR Rolling: Rolling windows shall be considered at a certain variable size (the size of the window shall be considered as input). </p>

### RN02  

<p align="justify"> The amount available should be split between the two methods, i.e. X% of the total amount should be allocated to Cumulative CAGR and 1-X% to Rolling CAGR.
<p>
> Nota: The percentage to be allocated to each method should be considered as a variable input respecting that the sum of both should give 100% of the amount available.  </p>

### RN03  
<p align="justify"> Once both rankings are available, the selection of the required top should be made, considering that it must have a minimum of one top two in each ranking.  
The number of top should be considered as a variable input and may be different for Cumulative CAGR and Rolling CAGR.  

### RN04  
<p align="justify"> Having selected the top, the allocation should be assigned with equal weights (EW). 

Example:  
<p align="justify"> If for Cumulative CAGR you have a top 4, then an allocation of 25% will be assigned to each selected strategy.  

>Nota: A strategy can be selected by both methods.

### RN05 
<p align="justify"> The calculation shall be made on a daily basis, considering a T2 delay.

### RN06  
The rebalancing deadline shall be considered as a variable input.

## 5. LIST OF NON-FUNCTIONAL REQUIREMENTS
|ID RNF |Non – functional requirements |Module / System | 
|:--:|:-------:|:----------------:|
|RNF1|NA|NA|                              

## 6. DEVELOPMENT OFFICERS  
|Name |Role |
|-------|----|
|Eddy Zavaleta| Manager|
|Sebastián Carreón| Developer|
|Luis Fábregas| QA team leader|

## 7. PRODUCT ASSUMPTIONS
<p align="justify"> 1. The documents must be reviewed and approved by the user area.</p>
<p align="justify"> 2. To have the availability of the people involved in the user area for doubts, clarifications, revisions and acceptance of the deliverables of the product. </p>
<p align="justify"> 3. The delivery, review and validation times for the deliverables committed in the product will be defined in the work schedule, however, the times for the fulfilment of each activity may be affected considering the following: </p>

   * <p align="justify"> Availability of stakeholders in the user area for the definition, review, clarification and validation of product requirements. </p> 
   * <p align="justify"> Validation and sign-off of deliverables according to the stages of the product. </p>

## 8. RESTRICTIONS TO BE CONSIDERED
<p align="justify"> The needs and requirement requests for the development area are defined in the ‘Software Requirements Specification (SRS)’ document that corresponds to the scope requested by the business areas, in case of an adjustment, a change control and redefinition of the work schedule will be carried out. </p>

## 9. EXCLUSIONS
<p align="justify"> The exclusions considered in the requirement are presented below, in order not to generate false expectations in the product that will be delivered to the business area. </p>

   * <p align="justify"> No improvements or changes are envisaged after acceptance of the requirements document at the beginning, during and at the end of the product development; where appropriate, the feasibility of a change control shall be stated. </p> 

## 10. GLOSSARY OF TERMS
|Term |Definition |
|-----|-----------|
|FR | Functional Requirement.|
|BR | Regla de negocio.|
|PC | Precondiciones.| 
|NFR| Non - Functional Requirement.|

## 11. APPENDICES
|Name of document |Document path | 
|-----------------|--------------|         
|Framework |  |    

## 12. AUTHORISATIONS  
|Elaborated |Authorised|
|-----------------|--------------|         
|<p> Melissa González </p> <p> Area: Development </p> <p> Role: Analyst </p> | <p> Luis Cárdenas </p> <p> Area: Research </p> <p> Role: Portfolio Manager </p>|      