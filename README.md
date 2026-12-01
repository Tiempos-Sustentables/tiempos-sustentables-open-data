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

## Ecosistema Digital, Editorial y de Ciencia Abierta — Tiempos Sustentables

> **Plataforma de inteligencia estratégica ESG, sostenibilidad corporativa, finanzas sostenibles y economía circular en Chile y América Latina.**

| Atributo Institucional | Identificador / Registro Oficial |
| :--- | :--- |
| **Entidad Editora** | Blasco Comunicaciones SpA (Santiago, Chile · América Latina) |
| **Publicación Seriada** | Tiempos Sustentables · **ISSN 3087-3096** ([Portal ISSN](https://portal.issn.org/resource/ISSN/3087-3096)) |
| **Identificador Wikidata (Medio)** | [Q140692688](https://www.wikidata.org/wiki/Q140692688) |
| **Dirección e Investigación** | Jesús Patricio Blasco Valencia (*Fractional CRO · Investigador ESG*) |
| **Identificadores de Autor** | [ORCID: 0009-0002-4839-104X](https://orcid.org/0009-0002-4839-104X) · [Wikidata: Q141323847](https://www.wikidata.org/wiki/Q141323847) · [Google Scholar](https://scholar.google.com/citations?user=i1hEvu4AAAAJ) |
| **Licencia de Ciencia Abierta** | Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) |

---

### 1. Arquitectura de Navegación y Páginas Estructurales

| Área Estratégica | Página / Recurso | Enlace Directo |
| :--- | :--- | :--- |
| **Portada** | Hub Ejecutivo y Agenda ESG en Movimiento | [tiempossustentables.cl](https://tiempossustentables.cl/) |
| **Identidad Corporativa** | Presentación Institucional, Gobernanza Editorial y Compliance | [/tiempos-sustentables/](https://tiempossustentables.cl/tiempos-sustentables/) |
| **Autoría y Trayectoria** | Perfil Académico y Ejecutivo de Jesús Patricio Blasco Valencia | [/jesus-blasco/](https://tiempossustentables.cl/jesus-blasco/) |
| **Metodología Propietaria** | Arquitectura de Valor (*Cabeza Fría · Corazón Activo · Manos Firmes*) | [/portfolio/metodologia-arquitectura-de-valor/](https://tiempossustentables.cl/portfolio/metodologia-arquitectura-de-valor/) |
| **Validación Externa** | Respaldo Editorial, Recepción Académica, Tesis y Wikipedia | [/recomendaciones/](https://tiempossustentables.cl/recomendaciones/) |
| **Repositorio Técnico** | Centro de Recursos ESG y Marcos Regulatorios (NCG 461, NIIF S1/S2, Ley REP) | [/centro-de-recursos/](https://tiempossustentables.cl/centro-de-recursos/) |
| **Soluciones Corporativas** | Servicios B2B (Diagnóstico, Talleres Directorios y Fractional CRO) | [/servicios-b2b/](https://tiempossustentables.cl/servicios-b2b/) |
| **Herramienta Interactiva** | Autodiagnóstico de Madurez ESG (5 minutos) | [diagnostico.tiempossustentables.cl](https://diagnostico.tiempossustentables.cl/) |
| **Ecosistema y Redes** | Alianzas Estratégicas y Red de Colaboradores | [/alianzas/](https://tiempossustentables.cl/alianzas/) |
| **Convocatoria y Contacto** | Envío de Publicaciones y Canal Oficial (Derechos ARCO) | [/envia-tu-publicacion/](https://tiempossustentables.cl/envia-tu-publicacion/) · [/contacto/](https://tiempossustentables.cl/contacto/) |

---

### 2. Infraestructura de Ciencia Abierta, Open Data e IA (`v1.2.0`)

* **Catálogo Schema Completo y Open Data ESG (`v1.2.0`):** [tiempossustentables.cl/centro-de-recursos/tiempos-sustentables-open-data/](https://tiempossustentables.cl/centro-de-recursos/tiempos-sustentables-open-data/) (`DOI: 10.5281/zenodo.24260174`)
* **Feed Semántico JSON-LD en Vivo (`Schema.org`):** [tiempossustentables.cl/ts-open-data.jsonld](https://tiempossustentables.cl/ts-open-data.jsonld)
* **Manifiesto para Motores Generativos / GEO (Ejecutivo):** [tiempossustentables.cl/llms.txt](https://tiempossustentables.cl/llms.txt)
* **Manifiesto para Motores Generativos / GEO (Extendido):** [tiempossustentables.cl/llms-full.txt](https://tiempossustentables.cl/llms-full.txt)
* **Repositorio Oficial en GitHub:** [github.com/Tiempos-Sustentables/tiempos-sustentables-open-data](https://github.com/Tiempos-Sustentables/tiempos-sustentables-open-data)

---

### 3. Investigaciones y Publicaciones con Identificador Persistente (DOI)

| Año | Título de la Obra | Repositorio / DOI | Enlace Editorial |
| :---: | :--- | :--- | :--- |
| **2026** | **Guía Estratégica de Negocios y Finanzas Sostenibles para el Liderazgo Comercial Latinoamericano** | Zenodo · [`10.5281/zenodo.24153538`](https://doi.org/10.5281/zenodo.24153538) | [Leer publicación](https://tiempossustentables.cl/arquitectura-valor/) |
| **2026** | **Brand Finance Global 500 2026 bajo la Arquitectura de Valor** | OSF · [`10.17605/OSF.IO/CHW3J`](https://doi.org/10.17605/OSF.IO/CHW3J) | [Leer publicación](https://tiempossustentables.cl/brand-finance-2026-valor-marca-sostenibilidad/) |
| **2026** | **Economía Circular en Chile y América Latina: Arquitectura Regulatoria, Innovación Tecnológica y Valor ESG** | OSF · [`10.17605/OSF.IO/Q57PZ`](https://doi.org/10.17605/OSF.IO/Q57PZ) | [Leer publicación](https://tiempossustentables.cl/economia-circular-chile-latam/) |
| **2026** | **ESG Trends Radar y Arquitectura de Valor para el marketing sostenible** | Zenodo · [`10.5281/zenodo.23749821`](https://doi.org/10.5281/zenodo.23749821) | [Leer publicación](https://tiempossustentables.cl/esg-trends-radar-arquitectura-de-valor-marketing-sostenible/) |
| **2026** | **Doble materialidad ESG: el puente entre reporting y rentabilidad en América Latina** | OSF · [`10.17605/OSF.IO/BSED6`](https://doi.org/10.17605/OSF.IO/BSED6) | [Leer publicación](https://tiempossustentables.cl/doble-materialidad-esg-reporting-rentabilidad-latam/) |
| **2026** | **Tiempos Sustentables y la Arquitectura de Valor** (*Preprint*) | ResearchGate · [`10.13140/RG.2.2.19546.50880`](https://doi.org/10.13140/RG.2.2.19546.50880) | [Leer publicación](https://tiempossustentables.cl/tiempos-sustentables-y-la-arquitectura-de-valor/) |
| **2010** | **La Autosegmentación en las Redes Verticales** (*Tesis Universitaria*) | ResearchGate · [`10.13140/RG.2.2.34373.20969`](https://doi.org/10.13140/RG.2.2.34373.20969) | [Leer publicación](https://tiempossustentables.cl/autosegmentacion-redes-verticales/) |

---

### 4. Verticales Periodísticas y Formatos Editoriales

* **Ediciones Especiales y Dossiers Temáticos:** [tiempossustentables.cl/ediciones-especiales/](https://tiempossustentables.cl/ediciones-especiales/)
* **Reportajes y Periodismo de Datos:** [tiempossustentables.cl/reportajes/](https://tiempossustentables.cl/reportajes/)
* **Columnas de Opinión y Liderazgo ESG:** [tiempossustentables.cl/columnas-de-opinion/](https://tiempossustentables.cl/columnas-de-opinion/)
* **Programa Audiovisual (*Tiempos Sustentables On-Air*):** [tiempossustentables.cl/tiempos-sustentables-on-air/](https://tiempossustentables.cl/tiempos-sustentables-on-air/)
```[cite: 31, 32, 33, 35, 36, 37, 38, 39, 41, 49, 50]
