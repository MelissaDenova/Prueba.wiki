### 1. GENERAL DETAILS OF THE REQUEST
|Need ID                   |REQ-2023Q4-01           |
|------------------------- |------------------------|
|Classification            |Business                |
|Requester                 |Luis de Villa           |
|Requesting area           |Business                |
|Name of the requirement   |Sales Scalability       |
|Date of request           |October 26, 2023        |
|Receiver                  |Eddy Zavaleta           |

### 2. LIST OF FUNCTIONAL REQUIREMENTS
| Request ID | Request | Acceptance criteria | Associated BR|
|:----------:|---------|---------------------|:------------:|
|FR1|Implement within the platform the rules established to be able to operate a fund. |As certain rules are required to be considered when trading, when executing an order, the platform must respect the points set out in the business rules section. |BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9|

### 3. PRECONDITIONS
|ID PC  |Preconditions|
|:-----:|-----------|
| PC1   | There is one fund which is made up of 4 sub-accounts.(Agregar imagen)|

### 4. BUSINESS RULES
|BR ID   |Business rule |
|:------:|--------------|
|BR1| <p> Each sub-account may be associated with a different way of choosing the tickers to be traded </p> `Example: it may be associated with a Blend, a fractal, etc.`|
|BR2| The fund should have global constraints (Agregar documento de constraints)|
|BR3| Each of the sub-accounts should have individual constraints that will define what can and cannot be included in the strategies.|
|BR4| Transaction costs shall be considered individually for each sub-account.|
|BR5| <p> The Sub-Accounts should behave as an individual and independent portfolio, but at the same time depend on the fund's response to them, thats is, they should consider both the individual constraints and the overall constraints of the fund to which they belong. </p> <p> `Example:` </p> <p> `* The fund is held with the sum of all its positions; within its constraints it states that for AAPL no more than 5% can be held.` </p> <p> `* Sub-account 1, which is associated with blend 1, is due to rebalance today, and within its positions, it chooses 10% for AAPL. ` </p> <p> `* Once the sub-account has chosen the 10% APPL, the fund reviews all its constraints and notifies the sub-account that it will have to take 5% from AAPL.`</p> Agregar imagen
|BR6|No more than 8% of the AOA may be sold.|
|BR7|<p> No cash may be held between days, all money must be invested in one position. </p> <p> `Example:` </p> Insertar imagen <p>`* For the T40 to be purchased on the 22nd day, an evaluation is carried out. For the example, let's assume that the evaluation resulted in 100M distributed as follows:` </p> Insertar imagen <p> `* Assuming that only 25 APPL and 25 MCSF could be sold because of the constraint that was put in place, the positions would be as follows:` </p> Insertar imagen <p> `*Having sold 25M of APPL and 25M of MCSF, there was still 50M available in cash, so 25M were distributed for TSLA and 25M for NVDA; this fulfils the restriction of not having cash for the next day and keeping everything invested in positions, however, the desired position was not reached, so the next day should be sought to buy what was missing for TSLA and NVDA.` </p>|
|BR8|If the sale is not enough to complete today's positions, the next day will be tried again (priority will always be given to pending purchases on the following day).|
|BR9|They should be sold first by the Small Caps.|

### 5. LIST OF NON - FUNCTIONAL REQUIREMENTS
|NFR ID |Non - Functional requirements |Module / System | 
|:-----:|------------------------------|----------------|
|NFR1|NA|NA|                              

### 6. DEVELOPMENT OFFICERS
|Name |Rol |
|-----|----|
|Eddy Zavaleta| Manager|
|Sergio Méndez| Developer|
|Luis Fábregas| QA team leader|

### 7. PRODUCT ASSUMPTIONS
<p align="justify"> 1. The documents must be reviewed and approved by the user area. </p>
<p align="justify"> 2. To have the availability of the people involved in the user area for doubts, clarifications, revisions and acceptance of the deliverables of the product. </p>
<p align="justify"> 3. The delivery, review and validation times for the deliverables committed in the product will be defined in the work schedule, however, the times for the fulfilment of each activity may be affected considering the following: </p>

   * <p align="justify"> Availability of stakeholders in the user area for the definition, review, clarification and validation of product requirements. </p> 
   * <p align="justify"> Validation and sign-off of deliverables according to the stages of the product. </p>

### 8. RESTRICTIONS TO BE CONSIDERED
<p align="justify"> The needs and requirement requests for the development area are defined in the ‘Software Requirements Specification (SRS)’ document that corresponds to the scope requested by the business areas, in case of an adjustment, a change control and redefinition of the work schedule will be carried out. </p>

### 9. EXCLUSIONS
<p align="justify"> The exclusions considered in the requirement are presented below, in order not to generate false expectations in the product that will be delivered to the business area. </p>

   * <p align="justify"> No improvements or changes are envisaged after acceptance of the requirements document at the beginning, during and at the end of the product development; where appropriate, the feasibility of a change control shall be stated. </p> 

### 10. GLOSSARY OF TERMS
|Term |Definition |
|-----|-----------|
|FR | Functional Requirement.|
|BR | Regla de negocio.|
|PC | Precondiciones.| 
|NFR| Non - Functional Requirement.|

### 11. APPENDICES
|Name of document |Document path | 
|-----------------|--------------|         
|NA |NA |      
