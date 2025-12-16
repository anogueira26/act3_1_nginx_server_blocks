# Actividad 3.1: Nginx Server Blocks y Location

## Objetivos
El objetivo de esta tarea es trabajar con el concepto de server block dentro de un servidor web Nginx.
Concretamente:
- Configurar múltiples server blocks en Nginx
- Aplicar directivas listen y server_name
- Implementar diferentes tipos de location
- Probar y validar la configuración mediante peticiones HTTP

## Archivo de configuración 
[act3_1.conf](./act3_1.conf)

## Validación
![test.sh](./img/ejecucion%20de%20test.png)

## Pruebas manuales
### Capturas de Portal
![pruebas de portal](./img/pruebas%20manuales%20de%20portal.png)
### Capturas de Docs
![pruebas de docs](./img/pruebas%20manuales%20de%20docs.png)
### Capturas de API
![pruebas de API](./img/pruebas%20manuales%20de%20api.png)
### Capturas de Dev (puerto 8080)
![pruebas de dev](./img/pruebas%20manuales%20de%20dev.png)
### Capturas de Default server
![prueba de Default server](./img/pruebas%20manuales%20de%20Default%20server.png)

## Problemas encontrados durante la tarea y cómo los solucionaste.
> Problemas a la hora de hacer el `sudo bash install.sh` me saltaban errores al ejecutarlos.

![problemainstall](./img/fallos%20al%20ejecutar%20el%20install.png)

>Ejecucion de `sudo bash install.sh` ya habiendo resuelto los errores.

![ejecinstall](./img/ejecucion%20correcta%20de%20install.png)

> A la hora de hacer las peticiones de las pruebas manuales, la configuración del proxy que tenía las redirigía al proxy del instituto, así que tuve que desactivarlo.

![desactivarproxy](./img/desactivar%20los%20proxys%20del%20instituto.png)
