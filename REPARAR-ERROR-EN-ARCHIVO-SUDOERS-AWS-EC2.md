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

Con el backup creado procedemos a realizar el **detach** en la sección **Volumes** seleccionamos el volumen de la instancia que vamos a recuperar (primaria en el ejemplo).
**Click derecho >> Detach Volume >> YES DETACH**

![](https://github.com/YairPR/AWS/blob/master/0007.jpg)

En la grilla podemos ver el estado del volumen que se encuentra in-use despues de detach debe pasar a available.
Una vez disponible el volumen de la instancia **"primaria"** procedemos a realizar el attach a la instancia **"secundaria"** de la siguiente forma: 
**Nota: Para este ejemplo usare otro volumen es solo referencial las imágenes.**

![](https://github.com/YairPR/AWS/blob/master/0008.jpg)

En este punto se debe **seleccionar** el id de la instancia **secundaria** . Si no sale la instancia secundaria que se ha creado para realizar la recuperación es muy probable que no este asignada la misma **ZoneAvailibilty** que se mencionó antes, en todo caso seleccionar la instancia y el campo **Device** para este caso dejarlo como esta **/dev/sdf** y **click en Attach.**

![](https://github.com/YairPR/AWS/blob/master/0009.jpg)

Se puede validar en la seccion volumes que el volumen adjuntado cambia de available a in-use; luego en la sección instances levantar la instancia ec2 (secundaria para este ejemplo). ** Click derecho >> Instance State >> start >> YES START**

**## 4. Reparar archivo dañado**

Conectar a ec2 "secundaria" median ssh con llave *.pem otrogada al momento de crear dicha instancia.
Realiar los siguiente una vez en la consola:
- **sudo su -**
- Ejecutar: **sudo lsblk** para validar los volúmenes adjuntados.
- Crear directorio para montar la unidad en mi caso xvdf2 que es la que contiene todo el filesystem 
**sudo mkdir -m 000 /vol-a**
- Montar unidad:
**sudo mount /dev/xvdf2 /vol-a**
- Verificar
**df Ph**

![](https://github.com/YairPR/AWS/blob/master/0010.jpg)

Luego de tener ya la unidad montada se puede ingresar con **cd /vol-a** y modificar el archivo sudoers.
**cd etc - ls -la sudoers -  vi sudoers**

Una vez terminado la modificación de desmonta la unidad: **sudo umount /dev/xvdf2 /vol-a** .
Para terminar se hace Detach del volumen reparado y se asigna nuevamente a la instancia primaria teniendo en cuenta que se debe asignar como unidad o dispositivo root **/dev/sda1** en mi caso;  se inicia la instancia y se valida la corrección del problema.
