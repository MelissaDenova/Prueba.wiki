## 1. DATOS GENERALES DEL REQUERIMIENTO
|ID Necesidad |REQ-2024Q2-01|
|------------------------- |-------------------|
|Clasificación |Research|
|Solicitante   |Luis Cárdenas|
|Área del solicitante |Research |
|Nombre del requerimiento |Traking Error |
|Fecha de solicitud |08 de Mayo, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LISTADO DE REQUERIMIENTOS FUNCIONALES
| ID Requerimiento | Requerimiento | Criterios de Aceptación | RN Asociada|
|:----------:|---------|---------------------|:------------:|
|RF1|<p align="justify"> Se requiere implementar un algoritmo que minimice el tracking error respecto a la cartera teórica sujeto a los constraints de escalabilidad, es decir, a lo que pudo comprar de cada acción. |<p align="justify"> Dado que se requiere tener un algoritmo que minimice el tracking error, cuando se realice la optimización de la cartera real utilizando la metodología propuesta, entonces se deberán visualizar los siguientes resultados: </p> <p> Fecha de inicio del análisis. </p> <p> Fecha de finalización del cálculo del rendimiento. </p> <p> Fechas a partir de las cuales se ejecutan los datos. </p> <p> Fechas de los cálculos de rendimientos. </p> <p> Rendimiento teórico. </p> <p> Rentabilidad real ya optimizada. </p> <p>Tracking error a priori y a posteriori. </p> |BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9, BR10, BR11, BR12, BR13|

## 3. PRECONDICIONES
|ID PC |Precondición|
|-----|-----------|
| PC1 |Los datos de entrada para el diseño del algoritmo serán los siguientes: <p> Base de datos de tickers. </p> <p> Volumen promedio a n días de los tickers seleccionados. (Variable) </p> <p> Daily return de los tickers. </p> <p> Daily returns de la cartera teórica.  </p>|

## 4. REGLAS DE NEGOCIO
### RN01  

<p align="justify"> Teniendo como entrada un listado de tickers, y el volumen promedio a “n” días de esos tickers, se deberá realiza el cálculo del monto máximo operable, considerando la regla de operar únicamente el porcentaje establecido del valor total. (El porcentaje se considerará como input variable).

Ejemplo: 
<p>Para este ejemplo, se consideran 30 días y un porcentaje máximo a operar del 8%. </p>

|Ticker data |Volume AVG 30D |8% del AVG Volume |
|:----------:|:---------------:|:------------------:|
|ACCD US Equity|$5,074,957.29|$405,996.58|
|ACMR US Equity|$ 59,834,022.85|$ 4,786,721.83|
|ADCT US Equity|$2,801,423.83|$224,113.91|

<p> ACCD US Equity = 5074957.29 (0.08) = 405996.58 </p>
<p> ACMR US Equity = 59834022.85 (0.08) = 4786721.83 </p>
<p> ADCT US Equity = 2801423.83 (0.08) = 224113.91 </p>

### RN02  

<p align="justify"> Se deberá realizar la asignación de pesos al modelo teórico para cada uno de los tickers listados conforme al valor obtenido en la estrategia utilizada.  
La sumatoria de los pesos debe ser igual a 100%.

Ejemplo: 
<p>Para el ejemplo se considerarán 100 tickers, por lo que el peso asignado a cada uno de ellos será de 1%. </p>

|Ticker data |Model Weight|
|:----------:|:----:|
|ACCD US Equity|1%|
|ACMR US Equity|1%|
|ADCT US Equity|1%|

### RN03  
<p align="justify"> Tomando como base el monto total que se quiere operar en el día, se deberá realizar el cálculo del monto teórico respecto a los pesos asignados en el modelo, para ello, se multiplica el monto total a operar por el peso teórico asignado a cada uno de los tickers. 

El monto total que se va a operar será un input variable. 

Ejemplo: 
<p> Monto a operar: $30,000,000 </p>
|Ticker Data|Model Weight|Monto Teórico| 
|:-----:|:----------------:|:----------------:|
|ACCD US Equity| 1% | $300,000|
|ACMR US Equity| 1% | $300,000|
|ADCT US Equity| 1% | $300,000|

ACCD US Equity = 30 000 000 (0.01) = 300 000  
ACMR US Equity = 30 000 000 (0.01) = 300 000  
ADCT US Equity = 30 000 000 (0.01) = 300 000  

### RN04  
Se deberán establecer límites máximos y mínimos para cada una de las acciones.  
El límite mínimo será 0% y el límite máximo se deberá considerar como input variable.  
Para establecer el valor del límite máximo en cada ticker, se deberá obedecer la siguiente condición: 
<p align="justify"> Si el resultado de dividir el monto máximo operable para cada ticker entre el monto total a operar a un día determinado es mayor que el límite máximo establecido, entonces se asigna el valor del límite máximo.  
Si no, el límite máximo será el valor cociente de la división. 

Ejemplo:  
Monto a operar: $30,000,000  
|Ticker Data|8% of AVG Volume |%Min|%Max| 
|:---------:|:---------------:|:----:|:----:|
|ACCD US Equity| $ 405,996.58 | 0%| 1.35%|
|ACMR US Equity| $ 4,786,721.83 |0%|5.0%|
|ADCT US Equity| $ 224,113.91 | 0%|0.75%|

%MAX ACCD US Equity = 405,996.58 / 30,000,000 = 1.35%  
%MAX ACMR US Equity = 4,786,721.83 / 30,000,000 = 15.95% (En este caso, el valor es mayor a 0.05 por lo que el límite máximo se considerará de 5%).  
%MAX ADCT US Equity = 224,113.91 / 30,000,000 = 0.75%  

### RN05 
<p align="justify">Previo al cálculo del tracking error se deberán calcular los rendimientos diarios tanto para la cartera teórica como para la cartera real.  
<p align="justify"> Se considerará como fecha pivote un día antes de operar; desde esa fecha comenzará el análisis y se calculará cuánto habría pagado esa cartera en los últimos “n” días, para ello, se deberá multiplicar el peso por los rendimientos diarios que ha tenido la emisora los últimos “n” días incluyendo la fecha pivote.   
<p align="justify"> El cálculo se deberá realizar considerando los pesos teóricos y los pesos actuales.   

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