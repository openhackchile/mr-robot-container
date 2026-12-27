Laboratorio Mr. Robot
Máquina de entrenamiento en Docker con servicios web y SSH, preparada para levantarse en Kali Linux. Está inspirada en Mr-Robot: 1 de VulnHub. Material de práctica de la asignatura OCY1104 Ciberseguridad Ofensiva.

Advertencia

Este contenedor es vulnerable a propósito. Úselo solo con fines educativos, en una máquina virtual dentro de una red de laboratorio aislada (por ejemplo, Red NAT de VirtualBox). No lo levante con la VM en modo puente, en un servidor ni en un equipo accesible desde internet.

El desafío
Encuentre las tres claves ocultas en la máquina:

clave-1-de-3.txt
clave-2-de-3.txt
clave-3-de-3.txt
La última requiere privilegios de administrador. Documente cómo obtuvo cada una.

Reglas

Trabaje solo a través de la red, como si fuera un equipo remoto. No use docker exec, docker cp ni docker export, ni revise el contenido de la imagen.
No publique soluciones ni claves en los issues de este repositorio.
Requisitos
Kali Linux de 64 bits (x86_64), con un usuario que pueda usar sudo.
Unos 5 GB de espacio libre en disco.
Puertos 80 y 22 libres en Kali.
Conexión a internet para la descarga y, si falta, para instalar Docker.
El script instala Docker si no está presente. Para instalarlo a mano:

sudo apt update
sudo apt install -y docker.io curl
sudo systemctl enable --now docker
En Kali, el paquete correcto es docker.io, no docker.

Instalación
El laboratorio se descarga desde la sección Releases, con la imagen ya construida. No es necesario clonar el repositorio.

Descargue el paquete en Kali:

wget https://github.com/USUARIO/REPOSITORIO/releases/latest/download/laboratorio-mrrobot-estudiantes.tar
Extráigalo:

tar -xf laboratorio-mrrobot-estudiantes.tar
cd laboratorio-mrrobot-estudiantes
Levante el laboratorio:

bash lab.sh up
La primera ejecución carga la imagen y puede tardar unos minutos. Al terminar, el script comprueba los servicios y muestra la dirección del objetivo.

Uso
Servicio	Dirección desde Kali
Web (80)	http://172.31.0.10/
SSH (22)	172.31.0.10
No se entregan credenciales: encontrarlas es parte del ejercicio.

Ejecute estos comandos dentro de la carpeta laboratorio-mrrobot-estudiantes:

Comando	Qué hace
bash lab.sh up	Crea o inicia el laboratorio
bash lab.sh check	Comprueba que los servicios respondan
bash lab.sh down	Lo detiene y conserva los cambios
bash lab.sh reset	Lo recrea desde cero y borra los cambios
bash lab.sh logs	Muestra los registros
bash lab.sh delete	Elimina el contenedor, la red y la imagen cargada
Red y puertos
Los puertos también se publican en la IP de Kali, por lo que otras máquinas de la misma red de laboratorio pueden acceder. Estas variables cambian ese comportamiento:

Variable	Valor por defecto	Para qué sirve
BIND_IP	0.0.0.0	IP de Kali donde se publican los puertos
HTTP_PORT	80	Puerto web en Kali
SSH_PORT	22	Puerto SSH en Kali
Por ejemplo, para limitar el acceso al propio Kali:

BIND_IP=127.0.0.1 bash lab.sh up
Las variables se aplican al crear el contenedor. Si ya existe, use reset en lugar de up y vuelva a indicarlas.

Actualizar a una versión nueva
Ejecute bash lab.sh delete, borre la carpeta y el archivo .tar anteriores, y repita la instalación. Se pierden los cambios hechos dentro de la máquina.

Problemas frecuentes
El puerto 80 o 22 ya está en uso. Kali tiene activo su propio Apache o SSH. Deténgalo:

sudo systemctl stop apache2
sudo systemctl stop ssh
O publique el laboratorio en otros puertos de Kali (en 172.31.0.10 siguen siendo 80 y 22):

HTTP_PORT=8080 SSH_PORT=2222 bash lab.sh up
Hay otro laboratorio activo. Los laboratorios de la asignatura usan los mismos puertos. Detenga el otro con bash lab.sh down en su carpeta, o use puertos distintos.

La imagen está incompleta o dañada. Borre el archivo .tar, descárguelo de nuevo y extráigalo.

Docker no responde. Revise su estado con sudo systemctl status docker.

El laboratorio dejó de funcionar durante la práctica. Ejecute bash lab.sh reset.

Uso responsable
Las técnicas practicadas aquí solo deben aplicarse en este entorno o en sistemas para los que se tenga autorización expresa.

Créditos
Inspirado en la máquina Mr-Robot: 1, publicada en VulnHub. Este proyecto es una recreación educativa independiente, sin relación con VulnHub ni con la serie Mr. Robot.
