## 1. GENERAL DETAILS OF THE REQUEST
|Need ID                   |REQ-2024Q2-01|
|------------------------- |-------------------|
|Classification            |Research           |
|Requester                 |Luis Cárdenas      |
|Requesting area           |Research           |
|Name of the requirement   |Traking Error      |
|Date of request           |May 08, 2024       |
|Receiver                  |Eddy Zavaleta      |

## 2. LIST OF FUNCTIONAL REQUIREMENTS
| Request ID | Request | Acceptance criteria | Associated BR|
|:----------:|---------|---------------------|:------------:|
|FR1|<p align="justify"> It is required to implement an algorithm that minimises the tracking error with respect to the theoretical portfolio subject to scalability constraints, i.e. what it could buy of each stock.|<p align="justify"> Since it is required to have an algorithm that minimises tracking error, when performing the actual portfolio optimisation using the proposed methodology, then the following results should be displayed: <p> Start date of the analysis. </p> <p> Completion date of the performance calculation.</p> <p> Dates from which data is run. </p> <p> Dates of return calculations.</p> <p> Theoretical yield. </p> <p> Actual performance already optimised. </p> <p> A priori and a posteriori error tracking. </p>|BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9, BR10, BR11, BR12, BR13|

## 3. PRECONDITIONS
|ID PC |Preconditions|
|-----|-----------|
| PC1 |The input data for the design of the algorithm shall be the following: <p> Ticker database.</p> <p> Average volume at n days of the selected tickers (Variable). </p> <p> Daily return of the tickers.</p> <p> Daily returns of the theoretical portfolio. </p>|

## 4. BUSINESS RULES
### BR01  

<p align="justify"> Having as input a list of tickers, and the average volume at "n" days of those tickers, the calculation of the maximum tradable amount shall be performed, considering the rule of trading only the established percentage of the total value. (The percentage shall be considered as a variable input).

Example: 
For this example, 30 days and a maximum trading percentage of 8% are considered.
|Ticker data |Volume AVG 30D |8% del AVG Volume |
|:----------:|:---------------:|:------------------:|
|ACCD US Equity|$5,074,957.29|$405,996.58|
|ACMR US Equity|$ 59,834,022.85|$ 4,786,721.83|
|ADCT US Equity|$2,801,423.83|$224,113.91|

<p> ACCD US Equity = 5074957.29 (0.08) = 405996.58 </p>
<p> ACMR US Equity = 59834022.85 (0.08) = 4786721.83 </p>
<p> ADCT US Equity = 2801423.83 (0.08) = 224113.91 </p>

### BR02  

<p align="justify"> The assignment of weights to the theoretical model for each of the listed tickers must be made according to the value obtained in the strategy used.  
The sum of the weights must equal 100%.

Example: 
For the example, 100 tickers will be considered, so the weight assigned to each ticker will be 1%.

|Ticker data |Model Weight|
|:----------:|:----:|
|ACCD US Equity|1%|
|ACMR US Equity|1%|
|ADCT US Equity|1%|

### BR03  
<p align="justify"> Based on the total amount to be traded on the day, the notional amount should be calculated with respect to the weights assigned in the model by multiplying the total amount to be traded by the notional weight assigned to each of the tickers.

The total amount to be operated will be a variable input.

Example: 
Amount to operate: $30,000,000
|Ticker Data|Model Weight|Theorical Amount| 
|:-----:|:----------------:|:----------------:|
|ACCD US Equity| 1% | $300,000|
|ACMR US Equity| 1% | $300,000|
|ADCT US Equity| 1% | $300,000|

ACCD US Equity = 30 000 000 (0.01) = 300 000  
ACMR US Equity = 30 000 000 (0.01) = 300 000  
ADCT US Equity = 30 000 000 (0.01) = 300 000  

### BR04  
Ceilings and floors shall be set for each of the actions.  
The minimum limit shall be 0% and the maximum limit shall be considered as a variable input.  
To set the value of the maximum limit in each ticker, the following condition shall be obeyed:  
<p align="justify"> If the result of dividing the maximum tradable amount for each ticker by the   total amount to be traded on a given day is greater than the maximum limit set, then the value of the maximum limit is assigned.  
Otherwise, the maximum limit will be the quotient value of the division.  

Example:  
Amount to operate: $30,000,000  
|Ticker Data|8% of AVG Volume |%Min|%Max| 
|:---------:|:---------------:|:----:|:----:|
|ACCD US Equity| $ 405,996.58 | 0%| 1.35%|
|ACMR US Equity| $ 4,786,721.83 |0%|5.0%|
|ADCT US Equity| $ 224,113.91 | 0%|0.75%|

%MAX ACCD US Equity = 405,996.58 / 30,000,000 = 1.35%  
%MAX ACMR US Equity = 4,786,721.83 / 30,000,000 = 15.95% (In this case, the value is greater than 0.05 so the maximum limit will be considered to be 5%).  
%MAX ADCT US Equity = 224,113.91 / 30,000,000 = 0.75%  

### BR05 
<p align="justify"> Before calculating the tracking error, the daily returns for both the theoretical portfolio and the real portfolio shall be calculated.  
<p align="justify"> The pivot date shall be considered as the day before trading; from that date, the analysis shall begin and the amount that the portfolio would have paid in the last "n" days shall be calculated by multiplying the weight by the daily yields that the issuer has had in the last "n" days including the pivot date.  
<p align="justify"> The calculation should be made considering the theoretical weights and the current weights.  

### BR06  
The days on which the Tracking Error will be calculated should a priori be considered as a variable input.  

### BR07  
Once the values of the NR5 are available, the daily differences between the target value and the actual value should be calculated.  
|Date |Theorical |Actual |Difference | 
|:---------:|:---------------:|:----:|:----:|
|28/02/2024| -0.252%| -0.212%| 0.041|
|29/02/2024| 0.229% |0.479|0.249|
|01/02/2024| 1.686% | 1.952|0.267|

### BR08  
<p align="justify"> The a priori tracking error value shall be obtained by calculating the standard deviation of the difference in daily returns between a theoretical portfolio and the actual portfolio as of "n" days prior, including the pivot date.  

_Tracking error = Standard deviation of (P - B)_  
_Where P is the portfolio return and B is the benchmark return._ 

To annualize the result, the value obtained for the standard deviation should be multiplied by the root of 252.  

### BR09  
<p align="justify"> The ex-post tracking error value shall be obtained by calculating the standard deviation of the difference in daily returns between a notional portfolio and the actual portfolio at "n" days from the trading day (day after the pivot date).  

_Tracking error = Standard deviation of (P - B)_  
_Where P is the portfolio return and B is the benchmark return._  

To annualize the result, the value obtained for the standard deviation should be multiplied by the root of 252.  

### BR10  
<p align="justify"> For the optimisation of the portfolio, the value obtained in Tracking error a priori shall be considered as a target and the following conditions shall be respected:  
1. The optimised percentage must be greater than or equal to the minimum established limit (0%).  
2. The optimised percentage must be less than or equal to the maximum established limit.  
3. The sum of the weights must be equal to 100%.  

### BR11  
<p align="justify"> For the final analysis of the methodology, the return for the theoretical portfolio and for the actual portfolio should be calculated by multiplying the returns of each ticker by its corresponding weight.  
Once these values are available, the difference between the theoretical return and the actual return is calculated.  

### BR12  
<p align="justify"> The amount invested shall not exceed a set value of the total volume traded (Parametric, not to exceed a threshold of the volume traded).  

### BR13  
<p align="justify"> The only eligible shares are those comprising the theoretical portfolio.  

## 5. LIST OF NON - FUNCTIONAL REQUIREMENTS
|NFR ID |Non - Functional requirements |Module / System | 
|:-----:|------------------------------|----------------|
|NFR1|The optimiser that will be used to find the optimal weight will be GRG.||                              

## 6. DEVELOPMENT OFFICERS
|Name |Rol |
|-----|----|
|Eddy Zavaleta| Manager|
|Sergio Méndez| Developer|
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
|<p> Melissa González </p> <p> Area: Development </p> <p> Role: Analyst </p> | <p> Luis Cárdenas </p> <p> Area: Research </p> <p> Role: Portfolio Manager </p>|      