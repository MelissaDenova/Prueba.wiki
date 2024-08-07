## 1. DATOS GENERALES DEL REQUERIMIENTO
|ID Necesidad |REQ-2024Q2-03|
|------------------------- |-------------------|
|Clasificación |Negocio|
|Solicitante   |Luis de Villa|
|Área del solicitante |Negocio|
|Nombre del requerimiento |Dashboard Estrategias|
|Fecha de solicitud |14 de Mayo, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LISTADO DE REQUERIMIENTOS FUNCIONALES
| ID Requerimiento | Requerimiento | Criterios de Aceptación | RN Asociada|
|:----------:|---------|---------------------|:------------:|
|RF1|<p align="justify"> Se requiere desarrollar un dashboard enfocado en estrategias con el fin de poder comparar cómo se comportan las cosas bajo diferentes métricas en Backtest, Out-of Sample y Real life performance.  |<p align="justify"> Dado que se requiere poder realizar comparativas bajo ciertas métricas, cuando el usuario ingrese el universo elegible de estrategias y el periodo de tiempo a analizar, el dashboard deberá mostrar los siguientes datos:  </p> <p> 1. Tres tablas, en donde se muestren las métricas de distintos rubros sobre las estrategias seleccionadas.  </p> <p> 2. Tres tablas en donde se muestre el valor relativo para cada estrategia respecto al valor que contiene el índice de referencia.  </p> <p> 3. Una tabla resumen de cada métrica con su gráfica correspondiente. </p> |BR1, BR2, BR3, BR4, BR5, BR6, BR7, BR8, BR9, BR10, BR11|

## 3. PRECONDICIONES
|ID PC |Precondición|
|-----|-----------|
| PC1 |Los datos de entrada para la vista del dashboard serán los siguientes: </p> <p> 1. Universo elegible de estrategias </p> <p> 2. Periodo que se considerará como base para el cálculo en: </p> <p> Backtest </p> <p> Out-of Sample </p> <p> Real life performance </p> <p> 3. Índice sobre el cual se realizará la comparativa. </p> <p> (Inputs Variables)|

## 4. REGLAS DE NEGOCIO
### RN01  

<p align="justify"> Se deberá realizar el cálculo de CAGR para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance. 
 
Ejemplo:  
Se realiza el cálculo basado en la siguiente fórmula:  

Fórmula:  
CAGR = Producto (1+ Rendimientos del periodo) ^ (365 / (Fecha fin – Fecha inicial)) -1

### RN02  

<p align="justify"> Se deberá calcular la desviación estándar para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance tomando como base los rendimientos pertenecientes a una estrategia en el periodo establecido. Se deberá anualizar el resultado.

Ejemplo:  
<p align="justify"> Se aplica la fórmula de desviación estándar a los rendimientos y se multiplica por la raíz de 252 para anualizar el resultado.  

Fórmula:  
<p align="justify"> St. Deviation = DESVEST.M (Rendimientos de la estrategia en el periodo) * raíz (252). 

### RN03  
<p align="justify"> Se deberá calcular el valor de Daily Historical VaR (95%) para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance.  

Ejemplo:  
<p align="justify"> Se realiza el cálculo del percentil al 5% a los rendimientos diarios que ha tenido la estrategia en el periodo establecido. 

### RN04  
<p align="justify"> Se deberá calcular el valor Rolling 12M Return Average para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance.  

Ejemplo:  
* <p align="justify"> El primer cálculo se realiza con el periodo de un año como base. Se divide el precio del día 252 entre el precio del día 1 del periodo. Al resultado se le resta 1.  
* <p align="justify"> Una vez obtenido el resultado del punto anterior, se calcula el promedio para cada estrategia de los valores obtenidos (Considerar el periodo).  

<p align="justify"> Para LowFCF_MctCap, T40, en Backtest se considera un periodo de 1997 a 2006, por lo que el promedio que se realice será sobre los datos de ese periodo para esa estrategia; aplica lo mismo para Out-of Sample y Real life Performance. 
 
### RN05 
<p align="justify"> Se deberá calcular el valor del Rolling 12M Return Median para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance.  

Ejemplo:  
* <p align="justify"> El primer cálculo se realiza con el periodo de un año como base. Se divide el precio del día 252 entre el precio del día 1 del periodo. Al resultado se le resta 1.  
* <p align="justify"> Una vez obtenido el resultado del punto anterior, se calcula la mediana para cada estrategia de los valores obtenidos (Considerar el periodo).  

<p align="justify"> Para LowFCF_MctCap, T40, en Backtest se considera un periodo de 1997 a 2006, por lo que la mediana que se realice será sobre los datos de ese periodo para esa estrategia; aplica lo mismo para Out-of Sample y Real life Performance.       

### RN06  
<p align="justify"> Se deberá calcular el valor de Worst Drawdown para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance.  

Ejemplo:  
* <p align="justify"> Calcula cuál es el valor máximo entre el precio de la fecha seleccionada y el precio de los días anteriores en el periodo establecido.  
* <p align="justify"> Realiza la división del precio de la fecha seleccionada entre el valor máximo obtenido en el paso anterior.  
* <p align="justify"> Al resultado de la división, se le resta 1.  
* <p align="justify"> Busca el valor mínimo entre 0 y el valor obtenido en el punto anterior.  

Fórmula:  
<p align="justify"> Min (0, Fecha actual / Max (Fecha actual: Fechas anteriores en el periodo) -1)  

* <p align="justify"> Una vez teniendo el resultado del punto anterior, se calcula cuál es el valor mínimo en la estrategia para el periodo establecido.   
    
### RN07  
<p align="justify"> Se deberá calcular el valor de Sharpe Ratio para todas las estrategias y el benchmark en Backtester, Out-of Sample y Real life Performance.  

Ejemplo:  
<p align="justify"> Realiza la división del valor obtenido en el CAGR entre el valor obtenido en la desviación estándar.  

### RN08  
<p align="justify"> Una vez teniendo las métricas para cada estrategia en Backtest, Out-of Sample y Real life Performance se deberá generar una tabla con los valores relativos respecto al índice de referencia en el periodo de tiempo establecido.  

Ejemplo:  
<p align="justify"> Para el ejemplo, se consideró como índice de referencia el SPY.

|      |[LowFCF_MktCap, T40]| SPY |
|----- |--------------------|-----|
|CAGR  | 33.04% | 8.16% |
|St. Deviation |19.24% | 19%|
|Daily Historical VaR (95%)| -1.84% | -1.95% |
|Rolling 12M Return Average | 36.59% | 7.62% |
|Rolling 12M Return Median |31.06% |10.28%|  
|Worst Drawdown| -33.66% | -47.50%| 
|Sharpe Ratio| 1.72 | 0.43 |

Para la tabla resumen, se divide el valor obtenido en la estrategia entre el valor obtenido en el SPY.  
CAGR = 33.04% / 8.16% = 4.05  
St. Deviation = 19.24% / 19 = 1.01  
Daily Historical VaR (95%) = -1.84% / -1.95% = 0.94 
 
### RN09  
<p align="justify"> Finalmente, una vez teniendo las tablas respecto al índice de referencia en Backtest, Out-of Sample y Real life performance, se deberán generar tablas resumen por cada valor estadístico incluyendo todas las estrategias.  
Se deberá poder agregar un Threshold a cada métrica (Input variable). 

### RN10  
<p align="justify"> Los valores que se visualizan en las tablas de la RN9 deberán ser mostrados en gráficas de barras.  

> Nota: La gráfica será con base en el índice seleccionado, solo para el ejemplo se consideró el SPY.  

### RN11  
<p align="justify"> El periodo seleccionado para Real life Performance, dependerá de los periodos que se utilicen en Backtest y Out-of Sample.

## 5. LISTADO DE REQUERIMIENTOS NO FUNCIONALES
|ID RNF |Requerimiento no funcional |Módulo / Sistema | 
|:--:|------------------------------|:----------------:|
|RNF1|Se requiere que los dashboards sean desarrollados en Power Bi.|Titania|
|RNF2|La data generada deberá permanecer almacenada para consultas posteriores.| Por definir|                              

## 6. RESPONSABLES DE DESARROLLO
|Nombre |Rol |
|-------|----|
|Eddy Zavaleta| Manager|
|Augusto González| Front end team leader|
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
|<p> Melissa González </p> <p> Área: Desarrollo </p> <p> Rol: Analista </p> | <p> Luis de Villa </p> <p> Área: Negocio </p> <p> Rol: Portfolio Manager </p>|