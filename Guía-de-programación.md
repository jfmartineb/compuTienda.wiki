Para poder trabajar en este proyecto hay que leer este documento enteramente. En este se encontrarán las normas que hay que seguir en cada una de las secciones del modelo MVC. Todas las recomendaciones dadas en esta guía son sacadas del libro Practical Laravel de Daniel Correa y Paola Vallejo.

## General
- Cuando se desea sacar la información de los modelos se usa utilizando los getters y los setters.
- Cuando se termine de programar se debe hacer el /vendor/bin/pint

## Modelos
Lo más importante de los modelos es que no se va a seguir con lo que se hace tradicionalmente en Laravel, que es dejar los archivos vacíos, sino que:
- Para empezar se deben especificar en modo de comentario que atributos tiene el objeto.
- Se deben especificar en modo de función las relaciones con las otras clases, evitar crear estas dependencias en las migraciones.
- Crear los setters y los getters para todos los atributos, ya que de esta manera se van a acceder en las otras clases, evitar el modo tradicional por arreglo asociativo.
- Realizar toda validación de los request en el modelo.

## Vistas
En esta sección se debe usar un template original, encontrado en la carpeta ```Public\views\layouts``` ya sea para la aplicación en general o para la vista de administrador. Además, se deben seguir las siguientes reglas:
- Bajo ninguna excepción se debe incluir código *php* en los archivos de vista, sino que solo se incluirán los comandos del template de este (*blade*) o código *html*.
- Toda la información que se reciba va a ser por medio de un arreglo asociativo llamado viewData.
- Todo archivo deberá incluir un título, un subtítulo y el contenido. 

## Controladores
Para los controladores se debe cumplir los principios DRY y SOLID. Además cumplir con las siguientes reglas:
- Toda información que se envíe a las vistas va a ser por medio de un arreglo asociativo llamado viewData.

## Rutas
Para cumplir con el diagrama de arquitectura, en el archivo de rutas no se va a incluir ninguna lógica. Toda dirección debe llevar a un controlador, y este liego se encargará de comunicarse con los modelos, las vistas u ambas dado el caso.