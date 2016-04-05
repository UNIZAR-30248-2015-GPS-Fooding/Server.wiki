# Requisitos

Es necesario tener instaladas las herramientas de Openshift, es decir, RHC. También es necesario tener el programa pgAdminIII

# Pasos a seguir

+ Abrir una terminal (cmd) y escribir `rhc port-forward -a smartcampus -n smartcampus`. Debería salir una tabla con servicios, IPs y puertos locales y en Openshift.

    Las IPs y puertos locales son los de nuestra máquina y son los que deberemos usar para abrir la conexión con la BD a través de pgAdmin.

    __Importante__: no cerrar la terminal ni hacer Ctrl + C. Es necesario que este proceso permanezca abierto mientras la conexión a la BD esté abierta.

+ Abrir pgAdminIII y crear una nueva conexión con los siguientes parámetros:

    Nombre: `el que queráis`

    Servidor: `localhost`

    Puerto: `5432` (o si marca un puerto diferente en la información que nos proporciona el comando port-forward, poner el que os especifique.

    BD de mantenimiento: `smartcampus` (el nombre de la aplicación, vamos)

    Usuario: el usuario administrador que marque la información de la página web

    Contraseña: la que marque la información de la página web

Damos a `aceptar`. Luego, damos doble clic sobre el grupo `Servidores` y aparecerá nuestra conexión. A continuación, doble clic de nuevo a la conexión para abrirla.

+ Para terminar la conexión: primero cerrar pgAdminIII de forma normal. Después cerrar la consola de comandos que habíamos abierto antes.

# Problemas que pueden suceder

+ El comando rhc port-forward no funciona: eso es que tienes instalada una versión de Ruby que no es la correcta. Si es necesario haz un downgrade a la versión 1.9.3, que es la que se ha utilizado en estos tutoriales.

    Este problema está causado por `net-ssh` (creo). La mejor (y única por lo que sé) opción es desinstalar rhc (`gem uninstall rhc`), desinstalar ruby y pasarse a la versión 1.9.3, reinstalando rhc y corriendo el comando `rhc setup` de nuevo (por si acaso).