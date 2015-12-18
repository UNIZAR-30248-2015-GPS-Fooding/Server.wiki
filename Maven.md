# Maven

## Tests automáticos

En OpenShift, para que Maven ejecute los tests de forma automática hay que modificar los parámetros con los que es llamada la herramienta. Esta modificación se realiza en un hook, cuyo nombre deberá ser `pre_build_jbossews-2.0`. Este hook (fichero) se encontrará alojado en `.openshift/action_hooks`, dentro del repositorio de Github de OpenShift.

Los contenidos de este fichero serán los siguientes:
> \#!/bin/sh
>
> export MAVEN_ARGS="clean package -Popenshift"

Si se cambia de Tomcat7 a otro Tomcat (u otra aplicación), se debe sustituir la parte de jbossews-2.0 por la de la nueva aplicación en concreto.

## Cobertura de código (automática)

Para la cobertura de código se ha utilizado el plugin **JaCoCo** de Maven. Para "instalarla", se ha de modificar el archivo pom.xml. Para saber más, referirse a [esta página](http://www.petrikainulainen.net/programming/maven/creating-code-coverage-reports-for-unit-and-integration-tests-with-the-jacoco-maven-plugin/) donde se explica cómo configurar el _pom.xml_ del proyecto.

A través del script de subida `push.bat` se actualiza el archivo _index.html_ de la carpeta _Reports_. Al abrir este archivo, se muestra la cobertura de codigo en formato html desglosada.