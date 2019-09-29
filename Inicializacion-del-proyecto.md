### **Base de datos**

Para la importación de base de datos se debe tener en cuenta lo siguiente:
* Estar previamente creada
* Debe llamarse "**uniajc**"
* Debe ser una base de datos MySQL o MariaDB

El script de creacion se encuentra en: [https://drive.google.com/open?id=1vT50xx63wTee44yXFA10v14--jsP2N-4](https://drive.google.com/open?id=1vT50xx63wTee44yXFA10v14--jsP2N-4) (uniajc.sql)

********************************************************
### **Importación de proyecto**

Deben bajar el proyecto clonando el repositorio _Sisgeho_ (https://github.com/kenjitm/Sisgeho) en sus equipos.
En **Netbeans** deben importar el proyecto y agregar un servidor **Tomcat 8.5**, el cual pueden descargar o utilizar el que se encuentra en (/) la raiz del proyecto.

Luego de importado el proyecto, es necesario que descarguen el archivo de configuración de JPA desde: [https://drive.google.com/open?id=1o5P_1zcG7BZtm07k_X_kr1PDfypg-a3B](https://drive.google.com/open?id=1o5P_1zcG7BZtm07k_X_kr1PDfypg-a3B) (persistence.xml) y pegarlo en _/src/config/_, dentro del cual deberán modificar los parametros de su base de datos, generalmente solo se debería modificar el nombre de la base de datos, el usuario y la contraseña.

********************************************************
### **Información general**
El driver de MySQL se encuentra en _/src/java mysql_
Siempre trabajar en la rama dev del repositorio. Actualmente existen dos ramas: dev y master. Por eso asegúrense de siempre realizar todos sus commit/push sobre esta rama.
La carpeta en donde se encuentran los archivos listados arriba es la siguiente: [https://drive.google.com/open?id=1QcekJoqMYykM7DifiNg5qB1a0kIv4tf0https://drive.google.com/open?id=1QcekJoqMYykM7DifiNg5qB1a0kIv4tf0](https://drive.google.com/open?id=1QcekJoqMYykM7DifiNg5qB1a0kIv4tf0)


