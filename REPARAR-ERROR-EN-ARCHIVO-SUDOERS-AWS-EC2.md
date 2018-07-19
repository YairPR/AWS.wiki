# Reparar Error en archivo **sudoers** en AWS EC2 - Fix error in file **sudoers** EC2

Al modificar el archivo sudoers y luego querer ingresar como root con **sudo su -** sale un mensaje de error:

-"parse error in /etc/sudoers"

Como al estar en nube el sistema operativo en este caso RedHat no se puede bootear para poder modificar el archivo y volver a carga el SO entonces se tiene que:

## **1. Ingresar AWS Consola Web.**

![](https://github.com/YairPR/AWS/blob/master/0001.jpg)

## **2. Ingresar en AWS a **EC2** en la parte izquierda **INSTANCES****

Se tiene que crear una nueva instancia EC2 teniendo en cuenta que debe tener la mis zona horaria o AvailibiltyZone que la instancia a recuperar.

![](https://github.com/YairPR/AWS/blob/master/0002.jpg)

Crear una nueva instancia validando la zonadisponible y la seccion de 

LauchInstance/Select (Seleccionar la misma plataforma de la instancia que va a recuperar) >> Configure Instance >> SubNet



