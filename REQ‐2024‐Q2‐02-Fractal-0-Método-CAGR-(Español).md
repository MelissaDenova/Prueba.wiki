## 1. DATOS GENERALES DEL REQUERIMIENTO
|ID Necesidad |REQ-2024Q2-02|
|------------------------- |-------------------|
|Clasificación |Research|
|Solicitante   |Luis Cárdenas|
|Área del solicitante |Research |
|Nombre del requerimiento |Fractal 0 Método CAGR |
|Fecha de solicitud |28 de mayo, 2024 |
|Receptor |Eddy Zavaleta |

## 2. LISTADO DE REQUERIMIENTOS FUNCIONALES
| ID Requerimiento | Requerimiento | Criterios de Aceptación | RN Asociada|
|:----------:|---------|---------------------|:------------:|
|RF1|<p align="justify"> Se requiere desarrollar un modelo basado en CAGR que permita clasificar las estrategias de inversión por su rendimiento histórico para así identificar tendencias a largo plazo y cambios estacionales a corto plazo. |<p align="justify"> Dado que se requiere clasificar estrategias de inversión, cuando se realice el cálculo de CAGR acumulada y Rolling se deberán obtener las estrategias con mejor rendimiento.|BR1, BR2, BR3, BR4, BR5, BR6|

## 3. PRECONDICIONES
|ID PC |Precondición|
|-----|-----------|
|PC1|Los datos analizados quedarán abiertos a cualquier serie de tiempo que se requiera|
|PC2| Se considera un delay T2.|
|PC3| No se asumió la escalabilidad, es decir, no se consideró la capacidad de la estrategia.|
|PC4| No se consideraron bróker fees.|

## 4. REGLAS DE NEGOCIO
### RN01  

<p align="justify"> Partiendo de las series de tiempo que serán analizadas, se deberán realizar 2 rankings utilizando la variable CAGR: 
<p align="justify"> 1. CAGR Acumulado: Se deberán considerar todos los datos disponibles hasta el momento. </p>
<p align="justify"> 2. CAGR Rolling: Se deberán considerar ventanas móviles a un determinado tamaño variable. (Se considerará como input el tamaño de la ventana). </p>

### RN02  

<p align="justify"> El monto que se tenga disponible se deberá repartir en ambos métodos, es decir, se asignará X% del monto total a CAGR Acumulado y 1-X% a CAGR Rolling.  

> Nota: El porcentaje que se asignará a cada método se deberá considerar como input variable respetando que la suma de ambos deberá dar el 100% del monto disponible.  

### RN03  
<p align="justify"> Una vez que se tengan ambos rankings, se deberá realizar la selección del top que se requiere, considerando que debe tener mínimo un Top dos en cada ranking.  
El número de top se deberá considerar como un input variable y podrá ser distinto para CAGR Acumulado y para CAGR Rolling. 

### RN04  
<p align="justify"> Teniendo la selección del top, el allocation se deberá asignar con pesos iguales (EW). 

Ejemplo:  
<p align="justify"> Si para CAGR Acumulado se tiene un top 4, entonces se le asignara un allocation de 25% a cada estrategia seleccionada

>Nota: Una estrategia puede ser seleccionada por ambos métodos. 

### RN05 
<p align="justify"> El cálculo se deberá realizar diariamente, considerando un delay T2.   

### RN06  
El plazo de rebalanceo se considerará como un input variable.

## 5. LISTADO DE REQUERIMIENTOS NO FUNCIONALES
|ID RNF |Requerimiento no funcional |Módulo / Sistema | 
|:--:|:-------:|:----------------:|
|RNF1|NA|NA|                              

## 6. RESPONSABLES DE DESARROLLO
|Nombre |Rol |
|-------|----|
|Eddy Zavaleta| Manager|
|Sebastián Carreón| Developer|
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
|Framework |  |      

## 12. AUTORIZACIONES  
|Elaboró |Autorizó | 
|-----------------|--------------|         
|<p> Melissa González </p> <p> Área: Desarrollo </p> <p> Rol: Analista </p> | <p> Luis Cárdenas </p> <p> Área: Research </p> <p> Rol: Portfolio Manager </p>|      