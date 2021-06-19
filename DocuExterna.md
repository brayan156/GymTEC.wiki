**Tecnológico de Costa Rica.**

**Área de Ingeniería en Computadores.**

**Bases de Datos.**

**GYM TEC**

**Semestre I 2021**

**Profesor: Marco Rivera.**

**Documentacion Externa:**

**Estudiantes:** 

- Brayan León (2018234632) 
- Juan Solís (2018151673)
- Tomás Segura (2018099729)



![Asset 5@4x-8](https://user-images.githubusercontent.com/38998436/120532907-6cf1cd80-c39d-11eb-8dab-b2aa2a442bd9.png =500x)


## Modelo Conceptual
![Modelos Conceptuales GYMTEC - Página 2](https://user-images.githubusercontent.com/48890546/122632541-9ba3bf80-d090-11eb-8133-d5e6962ad4be.png)
## Modelo Relacional
![Diagrama Relacional GYMTEC](https://user-images.githubusercontent.com/48890546/122632603-1a98f800-d091-11eb-9efd-86f9372df57f.png)

### Descripción de las estructuras de datos desarrolladas:
Utilizamos 15 tabla en total las cuales están denominadas como **TipoEquipo** , **Telefono** , **Equipo**,
**Sucursal**, **TratamientoSucursal**, **Tratamiento**, **Pedido** , **ProductoSucursal**, **Clase**, **ClaseCliente** , **Cliente** ,**Planilla**, **Empleado** ,**Puestos**, **Servicio** todas están tablas tiene su respectiva función, ya sea almacenar datos específicos para el usuario como los son **Cliente** y **Empleado** que se encargan de guardar datos que serán utilizados para acceder a la información de estos.

Las tablas intermedias las cuales permiten comunicar 2 o mas tablas son aquellas que guardan entre estas están **TratamientoSucursal**, **ProductoSucursal**, **ClaseCliente** ,  las cuales son necesarias para las comunicacion entre las tablas.

Otras tablas como lo son **TipoEquipo** ,  **Equipo**,**Sucursal**, **Tratamiento**, **Pedido** , , **Clase**, **Cliente** ,**Planilla**, **Empleado** ,**Puestos**, **Servicio**  son utilizada para la gestión de los gimnasio ya sea que son utilizados para crear ,editar, eliminar la información necearía para el uso de estos servicios. 


### Descripción de los Store Procedures, Triggers y Vistas implemendos:

###  Descripción detallada de la arquitectura desarrollada.

![DiagramaArquitectura - Diagrama de red básico](https://user-images.githubusercontent.com/48890546/122633833-d8bf8000-d097-11eb-8b1d-901deb5f860a.png)

En ente proyecto se crea pensando en una arquitectura web puesto que se plantea la idea de dos bases de datos distintas MogoDB y  SQL las cuales se comunican por medio de dos APIS en la nube , y una pagina web guardada en la nube la cual permite al usuario gestionar la información.

### Problemas conocidos:

### Azure y su incompatibilidad con reporting servicies  :

Hasta el momento el único problema conocido es este puesto que Azure bloquea , la descarga del servicio para crear el pdf de momento se esta trabajando para repara dicho problema puesto que no ha sido resuelto hasta el momento de crear este documento

### Mostrar un código de barras   :

Por cuestiones de tiempo no se implemento esta funcionalidad puesto que las librerías utilizadas no fueron útiles por lo tanto al vernos envueltos en una preocupación puesto que el día de entrega se acercaba decidimos como grupo no tomar en cuenta dicha funcionalidad.


### Problemas encontrados:

### Refresca la pagina:

Al observar que teníamos problemas en el monto de recarga la vista recordamos el problemas encontrado  utilizamos la investigación realizada en el proyecto anterior y que al  utilizar cookies para guardar datos y cuando se realiza el refech de la pagina lo datos no se perdían así que decidimos implementar dicha función para que al actualizar datos no perder dicha información

Bibliografía consultada: https://www.npmjs.com/package/ngx-cookie-service

## Conclusiones y Recomendaciones: 

### Conclusiones:

* Finalmente se logro concluir con un desarrollo regular de aplicación web en la nube (Front End y Back End)

* Se logra observar las ventajas de una Base de Datos no relacional en MongoDB para que permita el almacenamiento de los datos

* Actualmente logramos desarrollar una aplicación  en la nube Azure

* Obtuvimos una mejorar en el manejo de herramientas como Angular, Bootstrap, HTML5, CSS, Entity Framework, y Reporting Services, Cristal Reports 

### Recomendaciones:

* Se sugiere investigar de manera eficaz el manejo de herramientas en la nube como los son Azure o AWS puesto que son herramientas muy eficaces para el desarrollo en la nube

* Se recomienda comentar el código de una manera mas completa para que ninguno de los integrantes tenga dificultades para leer dicha información

* Se recomienda seguir aumentando el conocimiento en la herramienta como Angular, puesto que son de suma importancia para una desarrollo eficaz de una pagina web


### Bibliografías consultadas:

# Bibliografía consultada para el desarrollo:
* Se utilizo el siguiente link https://getbootstrap.com/docs/5.0/getting-started/introduction/ para el desarrollo del HTML , CSS de los componentes
* Se utilizo el siguiente link https://getbootstrap.com/docs/5.0/getting-started/download/n/ para la instalación de Bootstrap
* Se utilizo el siguiente link https://cli.angular.io/ para la instalación de angular 
* Del siguiente video para el estudio de HTML link https://www.youtube.com/watch?v=kN1XP-Bef7w&t=7082s
* Del siguiente video para el estudio de CSS link https://www.youtube.com/watch?v=OWKXEJN67FE&t=20849s
* Del siguiente remix para el estudio de Angular link https://www.youtube.com/watch?v=0eWrpsCLMJQ&list=PLC3y8-rFHvwhBRAgFinJR8KHIrCdTkZcZ
* del siguiente link se aprendió las bases de c# en visual studio https://docs.microsoft.com/en-us/visualstudio/get-started/csharp/?view=vs-2019
* Del siguiente link se aprendió sobre ionic: https://ionicframework.com/
* Links para comunicación http con Crystal Reports para generar pdf:
* El utilizo el link https://docs.microsoft.com/en-us/iis/publish/troubleshooting-web-deploy/web-deploy-error-codes#ERROR_EXECUTING_METHOD. para el uso de la herramienta AZURE
 https://stackoverflow.com/questions/51624534/download-pdf-file-angular-6-and-web-api/52874042

 http://csharp.net-informations.com/crystal-reports/csharp-crystal-reports-without-database.htm

 http://csharp.net-informations.com/crystal-reports/csharp-crystal-reports-export-pdf.htm

 https://www.codeproject.com/Questions/5246367/How-to-covert-crystal-report-to-bmp-and-send-to-re
