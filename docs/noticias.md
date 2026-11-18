# Noticias completas y sincronización

Contrato de próxima activación. Todas estas consultas requieren `x-api-key`;
ver [conexión y límites](integracion.md). Incluye noticias digitales e impresas
sin filtros por tipo o medio. La Tercera papel y La Segunda mantienen sus
endpoints específicos de ediciones y portadas.

## Listado compatible

```http
GET <BASE_URL>/api/noticias?hours=24&limit=100
x-api-key: <API_KEY>
```

Devuelve el arreglo JSON existente. hours: 1–72, predeterminado 14; limit:
1–500, predeterminado 200. Orden: scraped_at descendente. Para recuperar todo
el conjunto usar sincronización: esta modalidad conserva su máximo por consulta.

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

Un cuerpo ausente nunca se sustituye por la bajada. Consultar no dispara
scraping ni recuperación del cuerpo. Las fechas pueden ser null; para precisión
day no interpretar la medianoche como hora editorial.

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

El ID no cambia cuando llega un cuerpo o autor. Si pasó de versión 1 a 3 entre
consultas, se entrega directamente 3; no es un archivo de versiones intermedias.
La primera versión que reciba un cliente puede ser mayor que 1. La misma noticia
puede reaparecer actualizada; ignorar repeticiones de una versión ya guardada.

El cursor sigue incorporación y cambios, no la fecha editorial: una noticia
publicada antes pero incorporada después no se pierde por su published_at. Cada
página es consistente, pero el dataset no queda congelado entre páginas; una
noticia modificada puede moverse hacia adelante y entregarse posteriormente.
No construir ni interpretar cursores en el cliente.

## Parámetros y retención

sync=true conserva limit de 1–500, predeterminado 200. No combinar con hours ni
user_id: devuelve 400. cursor sin sync también devuelve 400.

El cursor expira a los 90 días de emisión. Un 410 indica que debe reiniciarse sin
cursor y reconciliar el histórico disponible por ID; no mezclar cursores viejos.
También puede ocurrir tras reconstruir la instancia. En una recarga por
reconstrucción usar el estado actual del servidor, sin comparar versiones de
épocas distintas.

La retención se mide por scraped_at; una actualización no extiende la vida de la
noticia. No se recupera información ya eliminada ni se emiten eventos de borrado.
Para purgar una copia local, el consumidor define su propia retención.

Ante cursor manipulado o inválido: 400. Clave inválida/revocada: 403. Parámetros
fuera de rango: 422. Límite: 429 con Retry-After. Otros errores de servicio no se
convierten en páginas vacías exitosas.
