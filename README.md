# DIRECTV Colombia EPG

Proyecto independiente para generar exclusivamente la guía XMLTV de DIRECTV Colombia.

## Fuente
- Guía oficial: https://www.directv.com.co/guia/guia.aspx
- Endpoint de programación: `https://www.directv.com.co/guia/guia.aspx/GetProgramming`
- Identificadores XMLTV: `directv.co.*`
- Zona horaria de origen: America/Bogota (UTC-05:00); XMLTV se publica en UTC (`+0000`).

## Archivos publicados
- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización
GitHub Actions actualiza la guía cada tres horas y permite ejecución manual. La publicación se realiza en la rama `gh-pages`.

Este repositorio es independiente de `ottlat/dtv.pe` y no modifica otros repositorios.
