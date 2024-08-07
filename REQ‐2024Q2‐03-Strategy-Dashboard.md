## 1. GENERAL DETAILS OF THE REQUEST
|Need ID |REQ-2024Q2-03|
|------------------------- |-------------------|
|Classification |Business|
|Requester  |Luis de Villa|
|Requesting area |Business|
|Name of the requirement |Strategy Dashboard|
|Date of request |May 14, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LIST OF FUNCTIONAL REQUIREMENTS
| Request ID | Request | Acceptance criteria | Associated BR|
|:----------:|---------|---------------------|:------------:|
|FR1|<p align="justify"> A strategy-focused dashboard needs to be developed in order to be able to compare how things perform under different metrics in Backtest, Out-of Sample and Real life performance.|<p align="justify"> Given the need to be able to make comparisons under certain metrics, when the user enters the eligible universe of strategies and the time period to be analyzed, the dashboard should display the following data: </p> <p> 1. Three tables, where the metrics of different items on the selected strategies are shown. </p> <p> 2. Three tables showing the relative value for each strategy with respect to the value contained in the benchmark index.</p> <p> 3. A summary table for each metric with its corresponding graph. </p> |BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9, BR10, BR11|

## 3. PRECONDITIONS
|ID PC |Preconditions|
|-----|-----------|
| PC1 |The input data for the dashboard view shall be the following:</p> <p> 1. Eligible universe of strategies.  </p> <p> 2. Period to be considered as the basis for the calculation in:</p> <p> Backtest </p> <p> Out-of Sample </p> <p> Real life performance </p> <p> 3. Index on which the comparison will be made </p> <p> (Variable Inputs)|

## 4. BUSINESS RULES
### RN01  

<p align="justify"> CAGR calculation should be performed for all strategies and benchmark in Backtester, Out-of Sample and Real life Performance.
 
Example:  
The calculation is based on the following formula: 

Formula:  
CAGR = Product (1+ Yields for the period) ^ (365 / (End date - Start date)) -1

### RN02  

<p align="justify"> The standard deviation shall be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance on the basis of the returns pertaining to a strategy in the stated period. The result shall be annualized.

Example:   
<p align="justify"> The standard deviation formula is applied to the returns and multiplied by the root of 252 to annualize the result. 

Formula:  
<p align="justify"> St. Deviation = DESVEST.M (Strategy returns over the period) * raíz (252). 

### RN03  
<p align="justify"> The Daily Historical VaR value (95%) should be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance. 

Example:   
<p align="justify"> A 5% percentile calculation is performed on the daily returns that the strategy has had in the set period. 

### RN04  
<p align="justify"> The Rolling 12M Return Average value shall be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance.  

Example:  
* <p align="justify"> The first calculation is made with the period of one year as a base. The price on day 252 is divided by the price on day 1 of the period. Subtract 1 from the result.   
* <p align="justify"> Once the result of the previous point is obtained, the average is calculated for each strategy of the values obtained (Consider the period).   

<p align="justify"> For LowFCF_MctCap, T40, in Backtest a period from 1997 to 2006 is considered, so the average will be calculated on the data of that period for that strategy; the same applies for Out-of Sample and Real life Performance. 
 
### RN05 
<p align="justify"> The value of the Rolling 12M Return Median should be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance.  

Example:  
* <p align="justify"> The first calculation is made with the period of one year as a base. The price on day 252 is divided by the price on day 1 of the period. Subtract 1 from the result.  
* <p align="justify"> Once the result of the previous point is obtained, the median is calculated for each strategy of the values obtained (Consider the period).   

<p align="justify"> For LowFCF_MctCap, T40, in Backtest a period from 1997 to 2006 is considered, so the median will be calculated on the data of that period for that strategy; the same applies for Out-of Sample and Real life Performance       

### RN06  
<p align="justify"> The Worst Drawdown value shall be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance.  

Example:  
* <p align="justify"> Calculates the maximum value between the price of the current date and the price of the previous days in the set period.   
* <p align="justify"> Divides the price of the current date by the maximum value obtained in the previous step  
* <p align="justify"> Subtracts 1 from the result of the division.  
* <p align="justify"> Searches for the minimum value between 0 and the value obtained in last step.  

Formula:  
<p align="justify"> Min (0, Current date / Max (Current date: Previous dates in the period) -1)  

* <p align="justify"> Once the result of the previous point is obtained, calculate the minimum value in the strategy for the established period.   
    
### RN07  
<p align="justify"> The Sharpe Ratio value shall be calculated for all strategies and the benchmark in Backtester, Out-of Sample and Real life Performance.  

Example:  
<p align="justify"> Perform the division of the value obtained in the CAGR by the value obtained in the standard deviation  

### RN08  
<p align="justify"> Once we have the metrics for each strategy in Backtest, Out-of Sample and Real life Performance, a table should be generated with the relative values with respect to the reference index in the established period of time.  

Example:  
<p align="justify"> For the example, the SPY was considered as the benchmark.

|      |[LowFCF_MktCap, T40]| SPY |
|----- |--------------------|-----|
|CAGR  | 33.04% | 8.16% |
|St. Deviation |19.24% | 19%|
|Daily Historical VaR (95%)| -1.84% | -1.95% |
|Rolling 12M Return Average | 36.59% | 7.62% |
|Rolling 12M Return Median |31.06% |10.28%|  
|Worst Drawdown| -33.66% | -47.50%| 
|Sharpe Ratio| 1.72 | 0.43 |

For the summary table, the value obtained in the strategy is divided by the value obtained in the SPY.  
CAGR = 33.04% / 8.16% = 4.05  
St. Deviation = 19.24% / 19 = 1.01  
Daily Historical VaR (95%) = -1.84% / -1.95% = 0.94 
 
### RN09  
<p align="justify"> Finally, once you have the benchmark tables in Backtest, Out-of Sample and Real life performance, you should generate summary tables for each statistical value including all strategies.  
It should be possible to add a Threshold to each metric (Variable Input). 

### RN10  
<p align="justify"> The values displayed in the RN9 tables shall be shown in graphs.  

> Note: The graph will be based on the selected index, only for the example the SPY was considered.    

### RN11  
<p align="justify"> The period selected for Real life Performance will depend on the periods used in Backtest and Out-of Sample.

## 5. LIST OF NON-FUNCTIONAL REQUIREMENTS
|ID RNF |Non – functional requirements |Module / System| 
|:--:|------------------------------|:----------------:|
|NFR1|Dashboards are required to be developed in Power Bi.|Titania|
|NFR2|The data generated shall remain stored for future reference.|To be define|                              

## 6. DEVELOPMENT OFFICERS
|Name |Role |
|-------|----|
|Eddy Zavaleta| Manager|
|Augusto González| Front end team leader|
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
|Mock-up |  |      

## 12. AUTHORISATIONS  
|Elaborated |Authorised |  
|-----------------|--------------|         
|<p> Melissa González </p> <p> Area: Development </p> <p> Role: Analyst </p> | <p> Luis de Villa </p> <p> Area: Business </p> <p> Rol: Portfolio Manager </p>|