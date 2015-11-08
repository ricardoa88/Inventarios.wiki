1. Acepte invitación para unirse a la cuenta ricardoa88 en github.

2. Inicie sesión en Github con su nombre de usuario y contraseña.

3. Para copiar el proyecto:

   a. Ingrese al repositorio del proyecto

   ![Paso3a](http://i.imgur.com/BbcW10O.png)
  
   b. Haga clic en el botón Fork.

   ![Paso3b](http://i.imgur.com/dYGZcbC.jpg)
  
   c. Seleccione su cuenta.
 
4. Para inicializar el repositorio:
   
   a. Cree la carpeta Inventarios del proyecto en una partición del disco duro del PC diferente a la del sistema operativo.
   
   b. Ejecute Git extensión y cree un nuevo repositorio.
 
   ![Paso4b](http://i.imgur.com/Dbt2crn.jpg)

5. Para crear la rama o branch:
   
   a. En el Git extensión haga clic en el botón Git bash
 
   ![Paso5a](http://i.imgur.com/5hjEyYS.jpg)

   b. En la consola escriba el siguiente comando para cambiarse a la nueva rama:
      
      _$ git checkout –b Desarrollo_

6. Para configurar el repositorio Origin:
   
   a. Diríjase a su copia del proyecto almacenado en Github 
   
   b. Haga clic en el botón para copiar la URL del repositorio
 
   ![Paso6b](http://i.imgur.com/dmRtEGB.jpg)

   c. En la consola escriba el siguiente comando:
      
   _$ git remote add origin_ 

   d. Seguido del comando pegue la URL de la copia del proyecto y oprima la tecla ENTER. Debe quedar de la siguiente manera: 

   _$ git remote add origin https://github.com/Nombredelrepositorio/Inventarios.git_

7. Para configurar el repositorio Master:

   a. Diríjase al proyecto principal ricardoa88/Inventarios almacenado en Github.

   b. Haga clic en el botón para copiar la URL del repositorio

   ![Paso7b](http://i.imgur.com/dmRtEGB.jpg)

   c. En la consola escriba el siguiente comandos:

      _$ git remote add upstream_

   d. Seguido del último comando pegue la URL del proyecto y oprima la tecla ENTER. Debe quedar de la siguiente manera: 
 
   ![Paso7d](http://i.imgur.com/R131y5N.jpg)

   e. Para ver los repositorios configurados en la consola escriba el siguiente comando:
      
      _$ git remote -v_
 
   ![Paso7e](http://i.imgur.com/QbCHRSD.jpg)

   f. En la consola escriba el siguiente comando:

      _$ git pull upstream Desarrollo_

   g. Ingrese sus credenciales de usuario (User name y password) y haga clic en el botón OK

   ![Paso7g](http://i.imgur.com/MOwMpe0.jpg)

   Si los pasos se han realizado correctamente se inicia la descarga del proyecto.

   ![Paso7g](http://i.imgur.com/xc9luFm.jpg)

   h. En la consola escriba el siguiente comando para crear una nueva rama personal para realizar los cambios (push) y no modificar la rama Desarrollo.

      _$ git checkout –b nombrerama Desarrollo_