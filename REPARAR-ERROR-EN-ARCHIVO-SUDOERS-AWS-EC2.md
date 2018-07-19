# Reparar Error en archivo **sudoers** en AWS EC2 - Fix error in file **sudoers** EC2

## **Definición del error**
Al modificar el archivo sudoers y luego querer ingresar como root con **sudo su -** sale un mensaje de error:

![](https://github.com/YairPR/AWS/blob/master/0004.jpg)

**-"parse error in /etc/sudoers"**

Como al estar en nube el sistema operativo en este caso RedHat no se puede bootear para poder modificar el archivo y volver a carga el SO entonces se tiene que:

## **Solución**
## **1. Ingresar AWS Consola Web.**

![](https://github.com/YairPR/AWS/blob/master/0001.jpg)

## **2. Ingresar a EC2 y crear una instancia**

En la parte izquierda selecciona INSTANCES ahora se tiene que crear una nueva instancia EC2 teniendo en cuenta que debe tener la misma zona horaria o **AvailibiltyZone** en mi caso es **us-west-2b** esto debe ser igual en las dos instancias ya que sino al momento de adjuntar o attach el volumen no mostrara la instancia a recuperar.

![](https://github.com/YairPR/AWS/blob/master/0002.jpg)

Crear la nueva instancia validando la zonadisponible y la seccion: 
**LauchInstance/Select (Seleccionar la misma plataforma de la instancia que va a recuperar) >> Configure Instance >> SubNet**

En mi caso la instancia para este ejemplo será: **secundaria** la cual vamos a mantener en **stopped** para esto hacemos **clik derech**o sobre la instancia y seleccionamos **instance state >> stop**

![](https://github.com/YairPR/AWS/blob/master/0003.jpg)

# **3. Volumenés EBS**

Antes de comenzar cualquier actividad se tiene que realizar un backup del volumen que presenta el problema para este caso validamos en la sección **instances** el **id de la instancia** y vamos a la sección **volumes** para validar que volumen esta adjunto a esa instancia. 

![](https://github.com/YairPR/AWS/blob/master/0005.jpg)

Luego procedemos a sacar backup en la sección de **snapshots >> create snapshot >> volume id (el que se validó anteriormente) >> una breve descripcion y presiona create snapshot** . Esto tomará un tiempo de acuerdo al tamaño del volumen.

![](https://github.com/YairPR/AWS/blob/master/0006.jpg)

Con el backup creado procedemos a realizar el **detach** en la sección **Volumes** seleccionamos el volumen de la instancia que vamos a recuperar.


