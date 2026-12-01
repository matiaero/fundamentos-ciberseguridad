
# Módulo 5: Enumeración y Análisis de Servicios

## Objetivo
Profundizar en los servicios identificados mediante Nmap y recopilar información relevante para investigar posibles vulnerabilidades.

## 1. Metodología de enumeración

1. Identificar puertos abiertos.
2. Reconocer servicios.
3. Detectar versiones.
4. Analizar configuraciones.
5. Investigar vulnerabilidades conocidas.
6. Evaluar riesgos.
7. Documentar hallazgos.

## 2. Servicios analizados

### FTP - Puerto 21
Servicio de transferencia de archivos.

Herramientas:
- Nmap.
- Cliente FTP.
- Searchsploit.

Se identificó vsFTPd 2.3.4 en Metasploitable 2.

### SSH - Puerto 22
Servicio de administración remota.

Se analizaron:
- Identificación de versiones.
- Conexión remota.
- Autenticación.
- Transferencia segura de archivos.

### HTTP/HTTPS - Puertos 80 y 443

Herramientas estudiadas:
- Nmap.
- curl.
- Nikto.
- Gobuster.

Comandos:

```bash
curl -I http://192.168.56.20
```

```bash
nikto -h http://192.168.56.20
```

```bash
gobuster dir -u http://192.168.56.20 -w /usr/share/wordlists/dirb/common.txt
```

### MySQL - Puerto 3306

Se estudió la exposición de bases de datos y los riesgos relacionados con:
- Acceso remoto.
- Autenticación.
- Configuración.
- Protección de información.

### Otros servicios identificados

- Telnet.
- SMB/Samba.
- NFS.
- VNC.
- AJP.
- Bindshell.

## 3. Identificación del sistema

Comandos utilizados:

```bash
uname -a
```

```bash
cat /etc/lsb-release
```

```bash
cat /etc/passwd
```

## Resultado de aprendizaje

Comprensión de la enumeración de servicios y recopilación de información técnica para identificar posibles debilidades de seguridad.
