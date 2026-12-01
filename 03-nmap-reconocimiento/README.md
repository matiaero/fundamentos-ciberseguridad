
# Módulo 3: Nmap - Reconocimiento y Enumeración

## Objetivo
Utilizar Nmap para descubrir equipos, identificar puertos abiertos y reconocer servicios y versiones.

## ¿Qué es Nmap?

Nmap (Network Mapper) es una herramienta utilizada para el descubrimiento y reconocimiento de redes.

Permite identificar:
- Equipos disponibles.
- Puertos abiertos.
- Servicios activos.
- Versiones de servicios.
- Información adicional del sistema objetivo.

## Comandos estudiados

### Escaneo básico
```bash
nmap 192.168.56.20
```

### Escaneo de todos los puertos TCP
```bash
nmap -p- 192.168.56.20
```

### Escaneo de puertos específicos
```bash
nmap -p 21,22,80,3306 192.168.56.20
```

### Detección de versiones
```bash
nmap -sV 192.168.56.20
```

### Scripts NSE predeterminados
```bash
nmap -sC -sV 192.168.56.20
```

### Detección mediante scripts de vulnerabilidades
```bash
nmap --script vuln 192.168.56.20
```

## Interpretación de resultados

Ejemplo de servicios identificados:

| Puerto | Servicio |
|---|---|
| 21/TCP | FTP |
| 22/TCP | SSH |
| 80/TCP | HTTP |
| 3306/TCP | MySQL |

## Práctica realizada

Reconocimiento de la máquina Metasploitable 2 mediante Nmap, identificación de puertos y detección de versiones de servicios.

## Resultado de aprendizaje

Capacidad para interpretar resultados de Nmap y utilizar la información obtenida como punto de partida para la enumeración y análisis de servicios.
