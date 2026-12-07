# API de Impakt

Consulta noticias de medios digitales e impresos, licitaciones de Mercado Público,
tendencias, cobertura y ediciones de prensa.

> Esta guía describe la nueva versión. Si ya tienes una integración, Impakt te
> confirmará cuándo usar la clave nueva.

Para empezar, solicita acceso en la sección API del dashboard y crea tu clave
individual (más detalles en la [puesta en marcha](docs/puesta-en-marcha.md)). Si no
tienes cuenta, escribe a [equipo@impaktmedia.cl](mailto:equipo@impaktmedia.cl). Envía la clave en el encabezado
`x-api-key`. La misma clave sirve para toda la API comercial. La consulta de
cobertura es pública.

| Información | Qué puedes consultar |
|---|---|
| [Noticias](docs/noticias.md) | Noticias recientes y sincronización de novedades por cursor |
| [Licitaciones](docs/licitaciones-v1.md) | Licitaciones abiertas, catálogo histórico, filtros, resúmenes y detalle |
| [Tendencias y cobertura](docs/medios.md) | Tendencias de Google y X y el último análisis disponible |
| [Ediciones de prensa](docs/medios.md#prensa) | Artículos y portadas de La Segunda y La Tercera |

Las consultas usan `GET`. Las respuestas son JSON, salvo las portadas, que
se entregan en JPEG. Los ejemplos usan marcadores y datos ilustrativos.

[Primera consulta y manejo de errores](docs/integracion.md) · [Habilitación y soporte](docs/puesta-en-marcha.md)
