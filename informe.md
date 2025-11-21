# Practica servidor web
## 1. Titulo
Implementación de un servidor web utilizando Docker, Nginx y contenedores para frontend y backend
## 2. Tiempo de duración
90 minutos 
## 3. Fundamentos:

Para esta práctica es importante comprender los conceptos esenciales relacionados con la contenedorización y la arquitectura cliente-servidor. Docker es una herramienta que permite empaquetar aplicaciones junto con sus dependencias dentro de contenedores. Estos contenedores son ligeros, portables y facilitan la ejecución de aplicaciones sin necesidad de configuraciones complejas en el sistema operativo anfitrión.

Un contenedor se comporta como un entorno aislado donde podemos ejecutar servicios como servidores web, aplicaciones backend o bases de datos. Esto permite que el frontend y backend funcionen en entornos controlados e independientes entre sí. En nuestro caso, el backend será una API falsa generada mediante json-server, mientras que el frontend será una aplicación que consulta esos datos para mostrarlos al usuario.

Además, se utiliza Nginx, que es un servidor web de alto rendimiento usado para servir archivos estáticos, manejar solicitudes HTTP y actuar como proxy inverso. En entornos reales, Nginx puede utilizarse también para balanceo de carga o como capa de seguridad.

Otro concepto importante es el proceso de creación de imágenes Docker mediante un archivo llamado Dockerfile, donde se define paso a paso cómo construir el entorno que ejecutará la aplicación. Una vez creada la imagen, podemos generar contenedores basados en ella para desplegar la aplicación en cualquier computadora con Docker instalado.

Finalmente, es fundamental comprender la comunicación entre contenedores y los mapeos de puertos. Cuando un contenedor expone un puerto, este debe conectarse al puerto correspondiente en la máquina anfitrión para permitir el acceso desde el navegador.


## 4. Conocimientos previos.
   
Para realizar esta práctica se debe tener claros los siguientes temas:

Comandos básicos de Linux

Uso de terminal PowerShell o bash

Navegación de carpetas

Instalación y uso básico de Docker

Manipulación de archivos JSON

Concepto de frontend y backend

## 5. Objetivos a alcanzar
   
Implementar contenedores utilizando Docker.

Ejecutar un servidor web para frontend usando Nginx.

Manipular archivos Dockerfile para contenedorización.

Crear un backend falso utilizando JSON Server.

Conectar el frontend con el backend alojados en contenedores distintos.

Validar la correcta comunicación entre servicios.
  
## 6. Equipo necesario:
  
Computador con Windows.

Docker Desktop instalado

Editor de código (VS Code )

Navegador web 

Archivos del proyecto frontend y backend
## 7. Material de apoyo.
   
   Documentación oficial de Docker

Guía del docente

Cheat Sheet de comandos Linux

Documentación de JSON Server

Documentación de Nginx
   
  
## 8. Procedimiento

Evidencia - Procedimiento y resultados Obtenidos
1.![alt text](<Captura de pantalla 2025-11-21 170436.png>)

2.![alt text](<Captura de pantalla 2025-11-21 170403.png>)

3.![alt text](<Captura de pantalla 2025-11-21 171717.png>)

4.![alt text](<Captura de pantalla 2025-11-21 170539.png>)

5.![alt text](<Captura de pantalla 2025-11-21 170555.png>)

## 9. Resultados esperados:
Al finalizar la práctica se espera que:

El backend JSON Server esté corriendo correctamente en un contenedor Docker.

El frontend haya sido contenedorizado y desplegado mediante Nginx.

La aplicación muestre correctamente los datos provenientes del backend.

Se validen las rutas del backend:

/classmates

/teachers

## 10. Bibliografía
Docker Inc. (2024). Docker Documentation. https://docs.docker.com

Node.js Foundation. (2024). Node.js Documentation.

Nginx Software Inc. (2024). Nginx Documentation.

JSON Server. npm Documentation.
