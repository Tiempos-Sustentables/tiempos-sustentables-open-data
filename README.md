# Tiempos Sustentables — Open Data

Repositorio público de datos estructurados, publicaciones, autoría y recursos de **Tiempos Sustentables**, plataforma editorial chilena especializada en inteligencia ESG, sostenibilidad corporativa, economía circular y finanzas sostenibles para Chile y América Latina.

El repositorio facilita el descubrimiento, la citación y la comprensión semántica de las entidades y publicaciones asociadas al sitio oficial. Es una fuente de referencia abierta para personas investigadoras, equipos de comunicación, buscadores y sistemas de recuperación de información.

**Versión del paquete:** v1.3.0
**Actualización:** 1 de diciembre de 2026
**Sitio canónico:** https://tiempossustentables.cl/
**Open Data en el sitio:** https://tiempossustentables.cl/centro-de-recursos/tiempos-sustentables-open-data/

## Identidad editorial

- **Entidad editorial:** Tiempos Sustentables.
- **Entidad operadora declarada:** Blasco Comunicaciones SpA.
- **Director y autor:** Jesús Patricio Blasco Valencia.
- **ORCID:** https://orcid.org/0009-0002-4839-104X
- **ISSN de la publicación en línea:** 3087-3096.
- **Entidad Wikidata:** https://www.wikidata.org/wiki/Q140692688
- **Temas principales:** inteligencia ESG, sostenibilidad corporativa, economía circular, finanzas sostenibles, doble materialidad, gobernanza y Ley REP.

La descripción anterior se basa en las páginas públicas del sitio y en el registro ISSN. No implica que el sitio esté indexado en un buscador académico específico ni que sus métricas hayan sido auditadas independientemente.

## Qué contiene

### Catálogo de publicaciones y recursos

- `data/author.json`: identidad, afiliación, áreas de conocimiento y perfiles externos.
- `data/publications.json`: catálogo JSON-LD de publicaciones, páginas canónicas, autores, repositorios, DOI y versiones relacionadas.
- `data/publications.csv`: versión tabular del catálogo para análisis y reutilización.
- `data/resource-center.json`: Centro de Recursos, ESG Trends Radar y herramienta de diagnóstico.
- `data/resource-center.csv`: versión tabular de los recursos.

### Arquitectura semántica

- `TS_Schema_completo.jsonld`: grafo JSON-LD de referencia con organización, publicación seriada, autor, páginas, obras, datasets, servicios y relaciones.
- `TS_Schema_completo_vista.html`: visor local del grafo con búsqueda por entidad.
- `distribucion_entidades.csv`: inventario de entidades y alcance previsto por URL.
- `metadatos_academicos.json`: metadatos `citation_*`, Dublin Core y PRISM separados del JSON-LD.
- `reglas_contenido_dinamico.json`: reglas para categorías, entradas, firmas invitadas, paginación y contenido dinámico.
- `Datos_condicionales.json`: datos pendientes o condicionados a revisión externa o de WordPress.

### Documentación de autoridad y citación

- `docs/verified-authority.md`: señales positivas verificadas, fuentes primarias, lenguaje recomendado y límites de las afirmaciones.
- `docs/citation.md`: formato de citación y jerarquía de fuentes.
- `docs/data-dictionary.md`: diccionario de campos y convenciones del catálogo.
- `LEEME.txt`: alcance, criterios de conservación y validación técnica.

## Identificadores y versiones canónicas

### Guía Estratégica de Negocios y Finanzas Sostenibles

La ficha vigente del sitio presenta la publicación como **v3** y utiliza como DOI principal:

`10.5281/zenodo.24153538`

La guía conserva como registros relacionados los DOI `10.5281/zenodo.20443604`, `10.5281/zenodo.20443605` y `10.5281/zenodo.22784717`. Los identificadores anteriores no deben eliminarse sin documentar su relación de versión en el repositorio de origen.

Ficha canónica: https://tiempossustentables.cl/arquitectura-valor/
Registro v3: https://doi.org/10.5281/zenodo.24153538

### Tiempos Sustentables Open Data

La ficha específica del sitio presenta la versión **v1.2.0** con DOI declarado:

`10.5281/zenodo.24260174`

El DOI `10.5281/zenodo.23618645` se conserva como registro relacionado de versiones anteriores del catálogo.

Ficha canónica: https://tiempossustentables.cl/centro-de-recursos/tiempos-sustentables-open-data/
Repositorio: https://github.com/Tiempos-Sustentables/tiempos-sustentables-open-data

## Señales técnicas públicas

El sitio oficial publica `robots.txt`, `sitemap.xml`, `sitemap-1.xml`, `llms.txt`, `llms-full.txt` y un endpoint JSON-LD en vivo. El endpoint responde como `application/ld+json` y es JSON válido. Estas señales ayudan a que buscadores y sistemas de IA descubran y relacionen entidades, pero no garantizan indexación, resultados enriquecidos ni posiciones en Google.

## Reglas de uso

- La página canónica del sitio y el DOI vigente de cada obra tienen prioridad para la citación.
- Los DOI anteriores se conservan como versiones relacionadas cuando el catálogo público los declara.
- Este repositorio no sustituye los registros oficiales de ISSN, Zenodo, OSF, ORCID, ResearchGate, Wikidata o Google Scholar.
- Una cita en Wikipedia, un boletín o una tesis debe describirse como cita o mención externa, no automáticamente como revisión por pares, certificación o validación institucional.
- La publicación de métricas o datasets no equivale a una auditoría independiente.
- No se afirma indexación real en Google ni en bases académicas sin evidencia específica.
- No se incluyen artículos completos ni archivos PDF con derechos restringidos.
- El grafo JSON-LD es una referencia de arquitectura; el marcado que recibe Google debe estar distribuido y ser coherente en cada URL del sitio.
- Los datos condicionales requieren revisión antes de incorporarse a páginas públicas o metadatos desplegados.

## Licencia

Los datos estructurados de este repositorio se publican bajo **CC BY 4.0**, salvo indicación distinta en cada recurso o archivo de origen.

## Historial de versiones

- `v1.3.0` — Sincronización de identidad, URL canónica de Open Data, DOI vigente de la Guía v3, DOI declarado de Open Data v1.2.0, documentación de autoridad verificable y criterios SEO/AEO prudentes.
- `v1.2.0` — Arquitectura completa de datos estructurados, visor HTML, metadatos académicos, reglas de contenido dinámico, inventario de entidades, datos condicionales y guía técnica.
- `v1.1.0` — Catálogo editorial inicial de publicaciones.
- `v1.0.0` — Versión inicial del repositorio Open Data.
