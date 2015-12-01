# Arquitectura del sistema

![Diagrama de paquetes del servidor](https://i.gyazo.com/a6ef9227de80d9ba126b7b173d209a7b.png)

* El paquete `data` contiene las clases que representan datos, en concreto, representación de recetas, usuarios... 
* El paquete `db` contiene los métodos de acceso a la Base de Datos. 
* El paquete `servlets` contiene los servlets, es decir, la parte del sistema que se encarga de recoger los datos de los clientes y devolver una respuesta bien formada. 
* El paquete `utils` contiene una miscelánea de métodos (funciones de seguridad y para mandar correos electrónicos).