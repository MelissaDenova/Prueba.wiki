### 1. DATOS GENERALES DEL REQUERIMIENTO 
|Id Necesidad               |REQ-2024Q1-06 Audit Log |
|-------------------------  |------------------------------------|
|Clasificación              |Negocio                             |
|Solicitante                |José Ángel Reyes                    |
|Área del solicitante       |Dirección                           |
|Nombre del requerimiento   |Audit Log                           |
|Fecha de solicitud         |15 de marzo, 2024                   |
|Receptor                   |Eddy Zavaleta                       |

### 2. LISTADO DE REQUERIMIENTOS FUNCIONALES
|ID Requerimiento |  Requerimiento   |Criterios de aceptación | RN Asociada |
|:---------------:|------------------|------------------------|:-----------:|
|RF1|Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo Titania.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de Titania, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo.|RN1, RN2|
|RF2| Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo Data.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de Data, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo. |RN1, RN2|
|RF3|Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo Builder.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de Builder, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo. |RN1, RN2|
|RF4|Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo Account Manager.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de Account Manager, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo. |RN1, RN2|
|RF5|Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo Excel AddIn.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de Excel AddIn, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo. |RN1, RN2|
|RF6|Crear un servicio que registre las acciones que cada usuario realiza dentro del aplicativo APIs.|Dado que se requiere tener una bitácora de las actividades que los usuarios realizan dentro de las APIs, cuando el perfil “n” ingrese a realizar una consultar de información sobre los logs, entonces el sistema deberá permitir al perfil “n” visualizar los siguientes datos: ID event, Date time, IP, Usuario, Action, Data/info, Aplicativo. |RN1, RN2| 

### 3. PRECONDICIONES
|ID PC            |  Precondiciones  |
|:-------------:|:-------------:|
| NA              | NA               |


### 4. REGLAS DE NEGOCIO 
|ID RN   |Regla de negocio |
|:------:|-----------------|
|RN1| Con fines de auditoría, se deberán guardar los siguientes datos para cada acción realizada por un determinado usuario dentro de los aplicativos utilizados en Tequila Capital: <p> *ID event: Indicador del número de evento. </p> <p>*Date time: Fecha – hora en la que ocurre el evento. </p> <p> *IP: IP del dispositivo desde el cual el usuario se está logueando.</p> <p>*User: Usuario que se está logueando. </p> <p>*Action: Enuncia la actividad que el usuario realiza. </p> <p>*Data/ info: Describe los cambios que el usuario realiza dentro del aplicativo, mostrando el valor anterior y el nuevo valor. </p> <p>*Aplicativo: Dentro de Tequila Capital, se tienen como aplicativos: Titania, Data, Builder, Account Manager, Excel AddIn y APIs, se deberá registrar en cuál de ellos genera impacto el evento realizado por un usuario.</p>|


### 5. LISTADO DE REQUERIMIENTOS NO FUNCIONALES
|ID RNF|Requerimiento No funcional  |Módulo / Sistema | 
|:-----:|------------------------------|------------------------|
|RNF1|El sistema deberá estar protegido contra el acceso no autorizado.|Titania, Data, Builder, Account manager, Excel AddIn, APIs.|                              
|RNF2|El servicio deberá soportar n cantidad de registros sin comprometer su rendimiento.|Titania, Data, Builder, Account manager, Excel AddIn, APIs.|


### 6. RESPONSABLES DE DESARROLLO
|Nombre  |Rol |
|-----|----|
|Eddy Zavaleta| Manager|
|Julio Pérez| Backend Team leader|
|Luis Fábregas| QA team leader|
          
### 7. SUPUESTOS DEL PRODUCTO 
<p><div class="text-justify"> 1. Los documentos deben ser revisados y contar con el visto bueno por el área usuaria. </div></p>
<p><div class="text-justify"> 2. Contar con la disponibilidad de las personas involucradas por parte del área de usuaria para dudas, aclaraciones, revisiones y aceptación de los entregables del producto. </div></p>
<p><div class="text-justify"> 3. Los tiempos de entrega, revisión y validación para los entregables comprometidos en el producto serán definidos en el cronograma de trabajo, sin embargo, los tiempos para el cumplimiento de cada actividad podrán verse afectados considerando lo siguiente: </div></p>

   * Disponibilidad de los involucrados por parte del área usuaria para la definición, revisión, aclaración y validación de los requerimientos del producto. 
   * Validación y visto bueno de los entregables conforme las etapas del producto. 

### 8. RESTRICCIONES A CONSIDERAR 
<p><div class="text-justify"> Las necesidades y solicitud de requerimiento para el área de desarrollo son definidos en el documento de “Software Requirements Specification (SRS)” que corresponde al alcance solicitado por las áreas de negocio, en caso de un ajuste se realizará un control de cambios y redefinición del cronograma de trabajo. </div></p>

### 9. EXCLUSIONES 
<p><div class="text-justify"> A continuación, se presentan las exclusiones que se consideran en el requerimiento, esto con el objetivo de no generar falsas expectativas en el producto que será entregado al área de negocio. </div></p>

   * No se contemplan mejoras o cambios una vez aceptado el documento de requerimientos al inicio, durante y al final del desarrollo del producto; en su caso se expondrá la viabilidad de un control de cambios. 

### 10. GLOSARIO DE TÉRMINOS
|Término          |Definición        |
|-----------------|------------------|
|RF | Requerimiento Funcional.|
|RN | Regla de negocio.|
|PC | Precondiciones. | 
|RNF| Requerimiento no funcional. |

### 11. ANEXOS 
|Nombre del documento   |Ruta del documento | 
|-----------------------|-------------------|         
|<p align="center"> <img width="120" height="120" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a8/NASA-Apollo8-Dec24-Earthrise.jpg/750px-NASA-Apollo8-Dec24-Earthrise.jpg"> </p>|https://github.com/MelissaDenova/Prueba/blob/main/Prueba%20GitHub.docx|      
| Prueba 2    |https://github.com/MelissaDenova/Prueba/blob/main/Prueba%20GitHub%20(2).docx                  |
|                       |                   |  

<p align="center">
  <img width="120" height="120" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a8/NASA-Apollo8-Dec24-Earthrise.jpg/750px-NASA-Apollo8-Dec24-Earthrise.jpg">
</p>

<img align="right" width="120" height="120" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a8/NASA-Apollo8-Dec24-Earthrise.jpg/750px-NASA-Apollo8-Dec24-Earthrise.jpg">

![Ejemplo](https://github.com/MelissaDenova/imagenes/blob/main/Imagen1.png)
