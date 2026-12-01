
# Módulo: OSINT y Reconocimiento de Información

## Objetivo

Conocer herramientas de inteligencia de fuentes abiertas (OSINT) para recopilar y analizar información disponible públicamente.

## 1. ¿Qué es OSINT?

OSINT (Open Source Intelligence) es la recopilación y análisis de información obtenida desde fuentes públicas.

Se utiliza en ciberseguridad para:
- Reconocimiento de organizaciones.
- Identificación de información expuesta.
- Investigación de dominios.
- Identificación de cuentas públicas.
- Análisis de superficie de exposición.

## 2. Herramienta utilizada: SpiderFoot

SpiderFoot es una herramienta de automatización de tareas OSINT.

Permite utilizar módulos para recopilar diferentes tipos de información.

## 3. Comandos practicados

Consultar ayuda:

```bash
spiderfoot -h
```

Listar módulos disponibles:

```bash
spiderfoot -M
```

Filtrar resultados relacionados con correos:

```bash
spiderfoot -M | grep -i email
```

Filtrar módulos relacionados con cuentas:

```bash
spiderfoot -M | grep -i account
```

Filtrar módulos relacionados con dominios:

```bash
spiderfoot -M | grep -i domain
```

## 4. Análisis de módulos

Se trabajó en la identificación de:
- Nombre del módulo.
- Funcionalidad.
- Requisitos de API.
- Disponibilidad gratuita.
- Información que puede recopilar.

Se revisó el módulo sfp_accounts, orientado a identificar cuentas en más de 200 sitios web.

## 5. Aprendizajes

- Conceptos de inteligencia de fuentes abiertas.
- Identificación de módulos OSINT.
- Uso de terminal para filtrar información.
- Análisis de funcionalidades y requisitos de herramientas.
- Reconocimiento de información pública.

## Consideraciones

Las actividades OSINT deben respetar la privacidad, la legislación aplicable y los límites de autorización.

**Estado:** Introducción y prácticas iniciales con SpiderFoot.
