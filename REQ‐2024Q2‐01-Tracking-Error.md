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
|FR1|It is required to implement an algorithm that minimises the tracking error with respect to the theoretical portfolio subject to scalability constraints, i.e. what it could buy of each stock.|Since it is required to have an algorithm that minimises tracking error, when performing the actual portfolio optimisation using the proposed methodology, then the following results should be displayed: <p>&#160; &#160; &#160;* 	Start date of the analysis. </p> <p>*Completion date of the performance calculation.</p> <p>*Dates from which data is run. </p> <p>*Dates of return calculations.</p> <p>*Theoretical yield. </p> <p>*Actual performance already optimised. </p> <p>*A priori and a posteriori error tracking.</p>|BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9, BR10, BR11, BR12, BR13|

## 3. PRECONDITIONS
|ID PC  |Preconditions|
|-----|-----------|
| PC1   |The input data for the design of the algorithm shall be the following: <p>*Ticker database.</p> <p>*Average volume at n days of the selected tickers (Variable).</p> <p>*Daily return of the tickers.</p> <p>*Daily returns of the theoretical portfolio.</p>|

## 4. BUSINESS RULES

### BR01  

Having as input a list of tickers, and the average volume at "n" days of those tickers, the calculation of the maximum tradable amount shall be performed, considering the rule of trading only the established percentage of the total value. (The percentage shall be considered as a variable input).

Example: 
For this example, 30 days and a maximum trading percentage of 8% are considered.
|Ticker data |Volume AVG 30D |8% del AVG Volume |
|:----------:|---------------|------------------|
|ACCD US Equity||$5,074,957.29|$405,996.58|
|ACMR US Equity||$ 59,834,022.85|$ 4,786,721.83|
|ADCT US Equity|$2,801,423.83|$224,113.91|

<p> ACCD US Equity = 5074957.29 (0.08) = 405996.58 </p>
<p> ACMR US Equity = 59834022.85 (0.08) = 4786721.83 </p>
<p> ADCT US Equity = 2801423.83 (0.08) = 224113.91 </p>

### BR02  

The assignment of weights to the theoretical model for each of the listed tickers must be made according to the value obtained in the strategy used.  
The sum of the weights must equal 100%.

Example: 
For the example, 100 tickers will be considered, so the weight assigned to each ticker will be 1%.

|Ticker data |Model Weight|
|:----------:|:----:|
|ACCD US Equity|1%|
|ACMR US Equity|1%|
|ADCT US Equity|1%|

### BR03  
Based on the total amount to be traded on the day, the notional amount should be calculated with respect to the weights assigned in the model by multiplying the total amount to be traded by the notional weight assigned to each of the tickers.


## 5. LIST OF NON - FUNCTIONAL REQUIREMENTS
|NFR ID |Non - Functional requirements |Module / System | 
|:-----:|------------------------------|----------------|
|NFR1|The system shall be protected against unauthorised access.|Titania, Data, Builder, Account manager, Excel AddIn, APIs.|                              
|NFR2|The service shall support n number of registrations without compromising performance.|Titania, Data, Builder, Account manager, Excel AddIn, APIs.|
|NFR3|The records generated should be durable, they can be archived but not deleted.|Titania, Data, Builder, Account manager, Excel AddIn, APIs.|

## 6. DEVELOPMENT OFFICERS
|Name |Rol |
|-----|----|
|Eddy Zavaleta| Manager|
|Julio Pérez| Backend Team leader|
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
|NA |NA |      
