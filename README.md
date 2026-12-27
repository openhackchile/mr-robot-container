# Laboratorio Mr. Robot

![Asignatura](https://img.shields.io/badge/OCY1104-Ciberseguridad_Ofensiva-1f2937)
![Entorno](https://img.shields.io/badge/Kali_Linux-x86__64-557C94?logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Inspiración](https://img.shields.io/badge/VulnHub-Mr--Robot%3A_1-b91c1c)

Máquina de entrenamiento en Docker con servicios web y SSH, preparada para desplegarse en Kali Linux. Está inspirada en **Mr-Robot: 1** de VulnHub y corresponde a material de práctica de la asignatura **OCY1104 Ciberseguridad Ofensiva**.

> [!CAUTION]
> Este contenedor es **vulnerable a propósito**. Úselo exclusivamente con fines educativos, dentro de una máquina virtual en una red de laboratorio aislada (por ejemplo, **Red NAT** de VirtualBox). **No** lo ejecute en modo puente (*bridged*), en un servidor ni en un equipo accesible desde internet.

## Tabla de contenidos

- [El desafío](#el-desafío)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Red y puertos](#red-y-puertos)
- [Actualizar a una versión nueva](#actualizar-a-una-versión-nueva)
- [Problemas frecuentes](#problemas-frecuentes)
- [Uso responsable](#uso-responsable)
- [Créditos](#créditos)

## El desafío

Obtenga las tres claves ocultas en la máquina objetivo y **documente el procedimiento** seguido para conseguir cada una:

- [ ] `clave-1-de-3.txt`
- [ ] `clave-2-de-3.txt`
- [ ] `clave-3-de-3.txt` *(requiere privilegios de administrador)*

> [!IMPORTANT]
> **Reglas del laboratorio**
>
> - Trabaje **únicamente a través de la red**, como si se tratara de un equipo remoto.
> - **No** utilice `docker exec`, `docker cp`, `docker export` ni inspeccione el contenido de la imagen.
> - **No** publique soluciones, pistas ni claves en los *issues* de este repositorio.

## Requisitos

- **Kali Linux de 64 bits (`x86_64`)** con un usuario que tenga permisos de `sudo`.
- **5 GB** de espacio libre en disco (aproximadamente).
- Puertos **80** y **22** libres en Kali (o puertos alternativos configurados mediante variables de entorno; vea [Red y puertos](#red-y-puertos)).
- Conexión a internet para descargar el paquete y, si falta, instalar Docker.

El script instala Docker automáticamente si no está presente.

<details>
<summary><strong>Instalación manual de Docker en Kali Linux</strong></summary>

```bash
sudo apt update
sudo apt install -y docker.io curl
sudo systemctl enable --now docker
```

> [!NOTE]
> En Kali Linux, el paquete correcto es **`docker.io`**, no `docker`.

</details>

## Instalación

El laboratorio se distribuye desde la sección **Releases** con la imagen ya construida; **no es necesario clonar el repositorio**.

1. Descargue el paquete en Kali:

   ```bash
   wget [https://github.com/USUARIO/REPOSITORIO/releases/latest/download/laboratorio-mrrobot-estudiantes.tar](https://github.com/USUARIO/REPOSITORIO/releases/latest/download/laboratorio-mrrobot-estudiantes.tar)
   ```

2. Extraiga el archivo y entre en la carpeta:

   ```bash
   tar -xf laboratorio-mrrobot-estudiantes.tar
   cd laboratorio-mrrobot-estudiantes
   ```

3. Levante el laboratorio:

   ```bash
   bash lab.sh up
   ```

La primera ejecución carga la imagen y puede tardar unos minutos. Al finalizar, el script verifica los servicios y muestra la dirección del objetivo.

## Uso

### Servicios expuestos

| Servicio | Dirección desde Kali |
| :--- | :--- |
| **Web (80)** | `http://172.31.0.10/` |
| **SSH (22)** | `172.31.0.10` |

> [!NOTE]
> No se entregan credenciales: descubrirlas forma parte del ejercicio.

### Gestión del laboratorio

Ejecute estos comandos dentro de la carpeta `laboratorio-mrrobot-estudiantes`:

| Comando | Acción |
| :--- | :--- |
| `bash lab.sh up` | Crea o inicia el laboratorio |
| `bash lab.sh check` | Comprueba que los servicios respondan |
| `bash lab.sh down` | Detiene el laboratorio y conserva los cambios |
| `bash lab.sh reset` | Lo recrea desde cero y **borra los cambios** |
| `bash lab.sh logs` | Muestra los registros del contenedor |
| `bash lab.sh delete` | Elimina el contenedor, la red y la imagen cargada |

## Red y puertos

Además de responder en `172.31.0.10`, los servicios se publican en la IP de Kali, permitiendo el acceso desde otras máquinas de la misma red de laboratorio. Puede ajustar este comportamiento con las siguientes variables de entorno:

| Variable | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `BIND_IP` | `0.0.0.0` | IP de Kali donde se publican los puertos |
| `HTTP_PORT` | `80` | Puerto web publicado en Kali |
| `SSH_PORT` | `22` | Puerto SSH publicado en Kali |

Ejemplo para restringir el acceso únicamente al propio Kali:

```bash
BIND_IP=127.0.0.1 bash lab.sh up
```

> [!TIP]
> Estas variables se aplican **al crear** el contenedor. Si el laboratorio ya existe, use `reset` en lugar de `up` y vuelva a indicar las variables.

## Actualizar a una versión nueva

> [!WARNING]
> Al actualizar se perderán todos los cambios realizados dentro de la máquina.

1. Desde dentro de `laboratorio-mrrobot-estudiantes`, elimine la instancia actual:

   ```bash
   bash lab.sh delete
   ```

2. Salga de la carpeta y borre los archivos anteriores:

   ```bash
   cd ..
   rm -rf laboratorio-mrrobot-estudiantes laboratorio-mrrobot-estudiantes.tar
   ```

3. Repita los pasos de la sección [Instalación](#instalación).

## Problemas frecuentes

<details>
<summary><strong>El puerto 80 o 22 ya está en uso</strong></summary>

Es probable que Kali tenga activos sus propios servicios Apache o SSH. Deténgalos con:

```bash
sudo systemctl stop apache2
sudo systemctl stop ssh
```

Alternativamente, publique el laboratorio en otros puertos de Kali (en `172.31.0.10` los servicios siguen en `80` y `22`):

```bash
HTTP_PORT=8080 SSH_PORT=2222 bash lab.sh up
```

*(Si el contenedor ya había sido creado, ejecute `reset` en lugar de `up`.)*

</details>

<details>
<summary><strong>Hay otro laboratorio activo</strong></summary>

Los laboratorios de la asignatura suelen compartir los mismos puertos. Detenga el otro laboratorio ejecutando `bash lab.sh down` en su carpeta, o levante este con puertos distintos mediante `HTTP_PORT` y `SSH_PORT`.

</details>

<details>
<summary><strong>La imagen está incompleta o dañada</strong></summary>

Borre el archivo `laboratorio-mrrobot-estudiantes.tar`, descárguelo nuevamente desde **Releases** y vuelva a extraerlo.

</details>

<details>
<summary><strong>Docker no responde</strong></summary>

Compruebe el estado del servicio con:

```bash
sudo systemctl status docker
```

</details>

<details>
<summary><strong>El laboratorio dejó de funcionar durante la práctica</strong></summary>

Restáurelo a su estado inicial ejecutando:

```bash
bash lab.sh reset
```

</details>

## Uso responsable

Las técnicas practicadas aquí solo deben aplicarse en este entorno controlado o en sistemas para los que exista **autorización expresa**.

## Créditos

Inspirado en la máquina **Mr-Robot: 1**, publicada en VulnHub. Este proyecto es una recreación educativa independiente, sin relación con VulnHub ni con la serie *Mr. Robot*.

