
# Módulo 4: Linux, SSH, SCP y SFTP

## Objetivo
Fortalecer conocimientos de administración Linux, acceso remoto y transferencia segura de archivos.

## 1. Comandos Linux estudiados

| Comando | Función |
|---|---|
| pwd | Muestra el directorio actual |
| ls | Lista archivos y directorios |
| ls -la | Muestra archivos, incluidos ocultos |
| cd | Cambia de directorio |
| mkdir | Crea directorios |
| cat | Muestra contenido de archivos |
| grep | Busca coincidencias de texto |
| whoami | Identifica el usuario actual |
| hostname | Muestra el nombre del equipo |
| uname -a | Muestra información del sistema |

## 2. SSH - Secure Shell

Permite establecer conexiones remotas cifradas para administrar otros sistemas.

Ejemplo:

```bash
ssh msfadmin@192.168.56.20
```

## 3. SCP - Secure Copy

Permite copiar archivos entre equipos utilizando SSH.

Enviar archivos:

```bash
scp archivo.txt msfadmin@192.168.56.20:/home/msfadmin/
```

Descargar archivos:

```bash
scp msfadmin@192.168.56.20:/home/msfadmin/archivo.txt .
```

## 4. SFTP - SSH File Transfer Protocol

Permite transferir y administrar archivos mediante una sesión sobre SSH.

Conexión:

```bash
sftp msfadmin@192.168.56.20
```

Comandos utilizados dentro de SFTP:

| Comando | Función |
|---|---|
| ls | Lista archivos remotos |
| lls | Lista archivos locales |
| pwd | Muestra directorio remoto |
| lpwd | Muestra directorio local |
| get | Descarga archivos |
| put | Sube archivos |
| exit | Finaliza la sesión |

## Prácticas realizadas

- Identificación de direcciones IP.
- Comprobación de conectividad.
- Identificación del puerto SSH.
- Conexión remota entre Kali y Metasploitable 2.
- Resolución de incompatibilidad de algoritmo de clave SSH.
- Creación y transferencia de archivos mediante SCP.
- Transferencia y administración de archivos mediante SFTP.

## Resultado de aprendizaje

Manejo de conexiones remotas Linux y transferencia de archivos entre sistemas mediante SSH, SCP y SFTP.
