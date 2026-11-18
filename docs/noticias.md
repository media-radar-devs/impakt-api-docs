# Noticias completas y sincronización

Todas estas consultas requieren `x-api-key`. Incluyen noticias digitales e
impresas. Consulta las ediciones y portadas de La Segunda y La Tercera en
[la referencia de prensa](medios.md#prensa).

## Listado de noticias recientes

```http
GET <BASE_URL>/api/noticias?hours=24&limit=100
x-api-key: <API_KEY>
```

Devuelve un arreglo JSON. `hours` acepta de 1 a 72 horas (14 por defecto) y
`limit` acepta de 1 a 500 noticias (200 por defecto). La ventana y el orden
se basan en `scraped_at`, con las más recientes primero. Para recorrer todo
el histórico disponible, usa la sincronización.

Campos existentes: id, url_hash, title, content, url, source, image_url,
published_at, scraped_at, raw_source_name. También entrega:

| Campo | Contenido |
|---|---|
| content | Bajada; no se reemplaza por cuerpo |
| body | Cuerpo íntegro disponible, sin recorte; null si falta |
| body_status | available o unavailable |
| authors | Autores disponibles; puede ser [] |
| url | Enlace digital; null en los impresos de esta API |
| publication_precision | day si solo se conoce el día; null en otros casos |
| version | Versión creciente de la noticia, conservando su id |
| changed_at | Fecha/hora del cambio visible registrado en Impakt |

Si el cuerpo no está disponible, `body` es `null` y `body_status` es
`unavailable`. Las fechas pueden ser `null`. Con precisión `day`, la hora
es convencional y solo se conoce la fecha de publicación.

## Descarga inicial e incremental

```http
GET <BASE_URL>/api/noticias?sync=true&limit=200
x-api-key: <API_KEY>
```

La primera descarga recorre todo el histórico disponible dentro de los 90 días
de retención actuales, sin prometer cobertura completa de cada medio. Registros
retenidos con edad desconocida también se incluyen. limit divide páginas, sin
limitar el conjunto total ni crear un máximo diario de noticias.

```json
{
  "noticias": [
    {
      "id": "00000000-0000-4000-8000-000000000001",
      "title": "Titular ilustrativo",
      "content": "Bajada",
      "body": "Cuerpo completo",
      "body_status": "available",
      "authors": ["Autora"],
      "source": "El Sur",
      "url": null,
      "publication_precision": "day",
      "version": 3,
      "changed_at": "2026-11-18T12:00:00+00:00"
    }
  ],
  "next_cursor": "<cursor-opaco>",
  "has_more": true
}
```

El ejemplo abrevia campos previos; la respuesta real los conserva. Continuar:

```http
GET <BASE_URL>/api/noticias?sync=true&limit=200&cursor=<cursor-opaco>
x-api-key: <API_KEY>
```

1. Guardar mediante upsert por id, aceptando una versión nueva o superior.
2. Confirmar/guardar next_cursor **después** de persistir la página.
3. Con has_more=true, continuar. Ante fallo de red/guardado, repetir desde el
   último cursor confirmado. Ante 429, esperar Retry-After y repetir esa consulta.
4. Con has_more=false, guardar igualmente next_cursor y usarlo para consultar
   novedades. Sin cambios: noticias=[] y has_more=false, con cursor para seguir.

Si una noticia vuelve a aparecer con el mismo `id`, guarda la versión más alta.
La sincronización entrega la versión disponible al consultar, por lo que pueden
saltarse números intermedios. Trata el cursor como un valor opaco y usa
siempre el último que guardaste.

## Parámetros y retención

`sync=true` admite `limit` de 1 a 500, con 200 por defecto. Usa `hours`
solo en el listado reciente y `cursor` solo en sincronización.

El cursor vence a los 90 días de emitido. Si recibes un `410`, vuelve a
consultar con `sync=true` sin cursor y reconcilia el histórico disponible por
`id` con el estado devuelto por la API.

La retención se mide por scraped_at; una actualización no extiende la vida de la
noticia. No se recupera información ya eliminada ni se emiten eventos de borrado.
Para purgar una copia local, el consumidor define su propia retención.

Ante cursor manipulado o inválido: 400. Clave inválida/revocada: 403. Parámetros
fuera de rango: 422. Límite: 429 con Retry-After. Otros errores de servicio no se
convierten en páginas vacías exitosas.
