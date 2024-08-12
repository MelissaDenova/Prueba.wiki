## 1. DATOS GENERALES DEL REQUERIMIENTO
|ID Necesidad |REQ-2024Q2-03|
|------------------------- |-------------------|
|Clasificación |Negocio|
|Solicitante   |Luis de Villa|
|Área del solicitante |Negocio |
|Nombre del requerimiento |Dashboard data alternativa|
|Fecha de solicitud |14 de Mayo, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LISTADO DE REQUERIMIENTOS FUNCIONALES
| ID Requerimiento | Requerimiento | Criterios de Aceptación | RN Asociada|
|:----------:|---------|---------------------|:------------:|
|RF1|<p align="justify"> Se requiere implementar un dashboard enfocado en data alternativa con el fin de poder comparar diferentes sectores respecto a Market Cap y Equal Weigth. |<p align="justify"> Dado que se requiere tener visibilidad sobre ciertos sectores respecto a Market Cap y Equal weight, cuando el usuario ingrese el universo elegible a utilizar, el dashboard deberá mostrar los siguientes datos:  </p> <p align="justify"> 1. Tabla que muestre el resumen de cuánto pagaron las empresas a determinados periodos, por Market Cap y por Equal Weight en cada sector.  </p> <p align="justify"> 2. La diferencia entre el porcentaje obtenido en Market Cap menos Equal weight. </p> <p> </p> <p align="justify"> 3. Una gráfica que muestre la diferencia obtenida en el punto 2. </p> |RN1, RN2, RN3, RN4, RN5, RN6, RN7, RN8|
|RF2|<p align="justify"> Se requiere implementar un dashboard con el objetivo de medir en cualquier fecha, ciertos valores estadísticos para una lista de tickers o ETFs.|<p align="justify"> Dado que se requiere visualizar información estadística de tickers en determinado periodo de tiempo, cuando el usuario ingrese el universo elegible de tickers o ETFs y la fecha desde la cual se requieren revisar las estadísticas, se deberán mostrar los siguientes datos: <p> 1. Historical Percentile – Momentum (3M, 6M) over SPY </p> <p>2. Average. </p> <p>3. Desviation. </p> <p>4. Relative (Index) vs Absolute Momentum. </p>|RN9, RN10, RN11, RN12, RN13|
|RF3|<p align="justify"> Se requiere desarrollar un dashboard con el objetivo de medir en cualquier fecha, ciertos valores estadísticos para una lista de estrategias.|<p align="justify"> Dado que se requiere visualizar información estadística de estrategias en determinado periodo de tiempo, cuando el usuario ingrese el universo de estrategias y la fecha desde la cual se requieren revisar las estadísticas, se deberán mostrar los siguientes datos: <p> 1. Historical Percentile – Momentum (3M, 6M) over Index. </p> <p> 2. Average </p> <p> 3. Deviation </p> <p> 4. YTD </p> <p> 5. Absolute Momentum </p>|RN14, RN15, RN16, RN16, RN17, RN18, RN19|
|RF4|<p align="justify"> Se requiere desarrollar un dashboard con el objetivo de poder visualizar los retornos a N días que han tenido las industrias.|<p align="justify"> Dado que se requieren visualizar los retornos que han tenido las industrias, cuando el usuario ingrese la cantidad de días sobre los cuales requiere la información, el sistema deberá mostrar los siguientes datos: <p align="justify"> 1. Una tabla con los retornos a los días solicitados y el valor promedio de estos valores. </p> <p align="justify"> 2. Una gráfica que muestre cada industria vs su TRR a n días. </p> |RN20, RN21, RN22|  


## 3. PRECONDICIONES
|ID PC |Precondición|
|-----|-----------|
| PC1 |<p align="justify"> Los datos de entrada para las vistas de los dashboards serán los siguientes:  <p align="justify"> 1. Universo elegible de tickers, ETFs o estrategias. </p> <p align="justify"> 2. Periodos que serán considerados para el cálculo. </p> <p align="justify"> 3. Para RF2 y RF3, se tendrá como input variable el índice a utilizar (Considerando que se debe tener la composición diaria del índice elegido). </p>|
|PC2| <p align="justify"> Los datos de entrada para la vista del dashboard en el apartado de Industrias serán los siguientes: <p align="justify"> 1. Cantidad de días sobre los que se requiere el cálculo de TRR. </p>|

## 4. REGLAS DE NEGOCIO
### Market Cap y Equal Weight
### RN01  

<p align="justify"> Teniendo como entrada un universo elegible de tickers, se deberá realizar la clasificación de estos por sector y por industria.  

### RN02  

<p align="justify"> Se deberán calcular los retornos a “n” días. (El número de días será un input variable). 

### RN03  
<p align="justify"> Se deberá realizar el cálculo de cuánto pesan las empresas en su sector por Market Cap y Equal Weight.  

Ejemplo: 
Para Mkt Cap  
Se realiza la sumatoria del valor Market Cap de todas las empresas pertenecientes al mismo sector, una vez teniendo esa suma, se divide el valor Market Cap de cada empresa entre el valor de la sumatoria.  

|ID| Market Cap | Sector | Sector Weight Mkt Cap | Sector Equal Weight | 
|:--:|:--------:|:------:|:---------------------:|:-------------------:|
|MSFT US Equity| 3,096,001 | Information Technology |23% |1.54% |
|AAPL US Equity| 2,874,067 | Information Technology |21% |1.54% |
|NVDA US Equity| 2,247,206 | Information Technology |17% |1.54% |
| ... | N | Information Technology | ... | ... | 
| | $ 13, 477,568 | | | |

MSFT US Equity = 3,096,001 / 13, 477,568 = 0.23  
AAPL US Equity = 2,874,067 / 13, 477,568 = 0.21  
NVDA US Equity = 2,247,206 / 13, 477,568 = 0.17  

Para Equal weight:  
Se dividen los pesos de forma proporcional entre todos los tickers del sector.

### RN04  
<p align="justify"> Se deberá realizar el cálculo de cuánto pesan las empresas en su industria por Market Cap y Equal Weight. 
 
Ejemplo:  
Para Market Cap:
<p align="justify"> Se realiza la sumatoria del valor Market Cap de todas las empresas pertenecientes a la misma industria, una vez teniendo esa suma, se divide el valor Market Cap de cada empresa entre el valor de la sumatoria. 

|ID| Market Cap | Industry | Industry Weight Mkt Cap | Industry weight EW | 
|:--:|:--------:|:------:|:---------------------:|:-------------------:|
|MSFT US Equity| 3,096,001 | Software |65% |5.88% |
|CRM US Equity| 268,496 | Software |6% |5.88% |
|ADBE US Equity| 213,226 | Software |4% |5.88% |
| ... | N | Software | ... | ... | 
| | $ 4,763,318 | | | |

MSFT US Equity = 3,096,001 / 4,763,318 = 0.65  
AAPL US Equity = 268,496 / 4,763,318 = 0.06  
NVDA US Equity = 213,226 / 4,763,318 = 0.04  

Para Equal weight:  
Se dividen los pesos de forma proporcional entre todos los tickers de la industria.

### RN05 
<p align="justify"> Se deberá realizar el cálculo de estadísticas a diferentes plazos para saber cuánto pagaron cada una de las empresas, multiplicado por cuanto pesan en el sector.  

> Nota: Cada plazo será un input variable, asociado a la RN2 de este documento.  

Ejemplo:  
|Empresa| TRR 30D | Sector Weight Mkt Cap | Sector Weight EW | 
|:--:|:----:|:------:|:-----:|
|MSFT US Equity | -1.27% | 23% | 1.54% | 
|AAPL US Equity | 6.31% | 21% | 1.54% |
|NVDA US Equity | 3.59% | 17% | 1.54% | 

Se multiplica el TRR al plazo que se requiera por el peso obtenido de cada empresa en el sector al que pertenece.  

Para Mkt Cap:  
MSFT US Equity = -1.27% * 23% = -0.29%  
AAPL US Equity = 6.31% * 21% = 1.35%  
NVDA US Equity = 3.59% * 17% = 0.60%  

Para Equal Weight:  
MSFT US Equity = -1.27% * 1.54% = -0.02%  
AAPL US Equity = 6.31% * 1.54% = 0.10%  
NVDA US Equity = 3.59% * 1.54% = 0.06%

| | Information Technology | Information Technology | 
|:--:|:----:|:------:|
| | Market Cap | Equal Weight |
| | Contr to Sector | Contr to Sector | 
|MSFT US Equity | -0.29% |-0.02%|
|AAPL US Equity | 1.35% | 0.10% | 
|NVDA US Equity | 0.60% | 0.06% | 

....
### RN06  
Los días sobre los cuales se calculará el Tracking Error a priori se deberá considerar como un input variable.

### RN07  
Una vez teniendo los valores de la RN5, se deberán calcular las diferencias diarias entre el valor teórico y el actual.  
|Date |Teórico |Actual |Diferencia | 
|:---------:|:---------------:|:----:|:----:|
|28/02/2024| -0.252%| -0.212%| 0.041|
|29/02/2024| 0.229% |0.479|0.249|
|01/02/2024| 1.686% | 1.952|0.267|

### RN08  
<p align="justify"> El valor del tracking error a priori se obtendrá calculando la desviación estándar de la diferencia de los rendimientos diarios entre una cartera teórica y la cartera real a “n” días previos, incluyendo la fecha pivote.

_Tracking error = Standard deviation of (P - B)_  
_Donde P es la rentabilidad de la cartera y B es la rentabilidad del índice de referencia._

Para anualizar el resultado, el valor obtenido en la desviación estándar deberá ser multiplicado por la raíz de 252.

### RN09  
<p align="justify"> El valor del tracking error a posteriori se obtendrá calculando la desviación estándar de la diferencia de los rendimientos diarios entre una cartera teórica y la cartera real a “n” días contando a partir del día que se opera (día posterior a la fecha pivote).   

_Tracking error = Standard deviation of (P - B)_  
_Donde P es la rentabilidad de la cartera y B es la rentabilidad del índice de referencia._  

Para anualizar el resultado, el valor obtenido en la desviación estándar deberá ser multiplicado por la raíz de 252. 

### RN10  
<p align="justify"> Para la optimización de la cartera, se deberá considerar como objetivo el valor obtenido en Tracking error a priori y se deberán respetar las siguientes condiciones:  
<p> 1. El porcentaje optimizado deberá ser mayor o igual al límite mínimo establecido (0%). </p>   
<p> 2. El porcentaje optimizado deberá ser menor o igual al límite máximo establecido. </p> 
<p> 3. La suma de los pesos deberá ser igual a 100%. </p>

### RN11  
<p align="justify"> Para el análisis final de la metodología se deberá calcular el rendimiento para la cartera teórica y para la cartera real multiplicando los retornos de cada ticker por su peso correspondiente.  

### RN12  
<p align="justify"> La cantidad invertida no deberá superar el valor establecido del volumen total negociado. (Paramétrico, no debe super un umbral del volumen operado). 

### RN13  
<p align="justify"> Las únicas acciones elegibles son las que componen la cartera teórica. 

## 5. LISTADO DE REQUERIMIENTOS NO FUNCIONALES
|ID RNF |Requerimiento no funcional |Módulo / Sistema | 
|:--:|------------------------------|:----------------:|
|RNF1|El optimizador que será utilizado para encontrar el peso óptimo será GRG. |NA|                              

## 6. RESPONSABLES DE DESARROLLO
|Nombre |Rol |
|-------|----|
|Eddy Zavaleta| Manager|
|Sergio Méndez| Developer|
|Luis Fábregas| QA team leader|

## 7. SUPUESTOS DEL PRODUCTO
<p align="justify"> 1. Los documentos deben ser revisados y contar con el visto bueno por el área usuaria. </p>
<p align="justify"> 2. Contar con la disponibilidad de las personas involucradas por parte del área de usuaria para dudas, aclaraciones, revisiones y aceptación de los entregables del producto. </p>
<p align="justify"> 3. Los tiempos de entrega, revisión y validación para los entregables comprometidos en el producto serán definidos en el cronograma de trabajo, sin embargo, los tiempos para el cumplimiento de cada actividad podrán verse afectados considerando lo siguiente:  </p>

   * <p align="justify"> Disponibilidad de los involucrados por parte del área usuaria para la definición, revisión, aclaración y validación de los requerimientos del producto. </p> 
   * <p align="justify"> Validación y visto bueno de los entregables conforme las etapas del producto. </p>

## 8. RESTRICCIONES A CONSIDERAR
<p align="justify"> Las necesidades y solicitud de requerimiento para el área de desarrollo son definidos en el documento de “Software Requirements Specification (SRS)” que corresponde al alcance solicitado por las áreas de negocio, en caso de un ajuste se realizará un control de cambios y redefinición del cronograma de trabajo. </p>

## 9. EXCLUSIONES
<p align="justify"> A continuación, se presentan las exclusiones que se consideran en el requerimiento, esto con el objetivo de no generar falsas expectativas en el producto que será entregado al área de negocio. </p>

   * <p align="justify"> No se contemplan mejoras o cambios una vez aceptado el documento de requerimientos al inicio, durante y al final del desarrollo del producto; en su caso se expondrá la viabilidad de un control de cambios. </p> 

## 10. GLOSARIO DE TÉRMINOS
|Término |Definición |
|-----|-----------|
|RF | Requerimiento funcional.|
|RN | Regla de negocio.|
|PC | Precondiciones.| 
|RNF| Requerimiento no funcional.|

## 11. ANEXOS
|Nombre del documento |Ruta del documento | 
|-----------------|--------------|         
|Maqueta |  |      

## 12. AUTORIZACIONES  
|Elaboró |Autorizó | 
|-----------------|--------------|         
|<p> Melissa González </p> <p> Área: Desarrollo </p> <p> Rol: Analista </p> | <p> Luis Cárdenas </p> <p> Área: Research </p> <p> Rol: Portfolio Manager </p>|