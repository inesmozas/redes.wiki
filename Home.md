### Esta es la Wiki de la Practica 2 del curso de Redes de Comunicaciones de la UAM 2019

Aquí cubrimos toda la información a cerca de la práctica 2 de Redes de Comunicaciones de la UAM, en la que se desarrollan los conocimientos sobre seguridad y criptografía.
Utilizando un servicio de almacenamiento seguro de ficheros, llamado SecureBox, accesible mediante una API REST, diseñamos e implementamos un cliente que consuma el servicio proporcionado por el servidor y que permita una serie de acciones desde la línea de comandos.

Este proyecto se desarrolla en Python3.

***
**Introducción**
- [Descripción del servidor SecureBox](#description-server)
- [Descripción del cliente implementado](#description-client)
***

### Descripción del servidor SecureBox #description-server
Como bien hemos comentado, en esta práctica se trabaja con un servicio de almacenamiento seguro de ficheros accesible mediante una API REST. Este servicio aporta dos funcionalidades:

1. Repositorio de identidades: los usuarios registran sus identidades (clave pública y datos de identificación), de forma que otros usuarios puedan buscarles, obtener su clave pública y enviarles archivos.
2. Almacén de archivos: los archivos no se envían directamente al usuario destinatario, sino que son almacenados en el servidor, para que éste pueda recogerlos posteriormente.

### Descripción del cliente implementado #description-client
Conociendo ya las funcionalidades del servidor, mostramos aquellas que debe permitir nuestro cliente:
1. Gestionar identidades: crear, exportar, buscar y borrar identidades. Cabe resaltar que un usuario solo podrá tener una identidad en cada momento.
2. Cifrar y firmar archivos de formar local.
3. Enviar un archivo al servicio SecureBox previamente cifrado y firmado.
4. Recibir un archivo almacenado en SecureBox, comprobando tras su descarga su firma digital.
