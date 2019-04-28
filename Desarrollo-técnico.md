# Decisiones de diseño sobre la estructura del proyecto

Para desarrollar esta proyecto comenzamos planteándonos como deberíamos separar las funcionalidades que debe permitir el cliente para obtener una buena estructura del código.

Decidimos separar el código en cuatro ficheros diferentes, cada uno de ellos encargado de implementar una funcionalidad concreta.

###### cryptography.py
Este fichero es el que contiene las funciones encargadas de cifrar y firmar archivos de forma local. 

Decidimos en éste realizar una descomposición funcional que permite además cifrar y firmar no un archivo de forma local, sino únicamente el contenido del archivo. Esto será útil para enviar y recibir archivos del servidor.

###### users.py
Implementamos en éste todas las funcionalidades relacionadas con el usuario. Éstas son aquellas que permiten gestionar las identidades de los usuarios (crear, exportar, buscar y borrar identidades). 

Además añadimos la funcionalidad *obtener clave pública de un usuario*, que no se especifica en el enunciado proporcionado pero que es necesaria para realizar algunas acciones como encriptar o verificar firma. 
Decidimos incorporarla en este fichero ya que consideramos que esta relacionada con el usuario.

###### files.py
Únicamente queda entonces todo lo relacionado con los archivos y el servidor. 

Decidimos por tanto que este sea el fichero encargado de implementar las funciones necesarias para enviar archivos y recibirlos del servicio SecureBox.

###### securebox_client.py
Este es el main del proyecto, en encargado de permitir acciones desde la línea de comandos.

A continuación, pasamos a explicar más en detalle las decisiones que hemos tomado en cada uno de estos ficheros.

### Criptografía





### Usuarios





### Ficheros





### Cliente



## Dificultades y limitaciones


## Funcionalidad adicional