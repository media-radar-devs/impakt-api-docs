# Conexión y uso

Impakt te entrega la URL base HTTPS y una clave individual durante la
[habilitación](puesta-en-marcha.md). Configura ambas en el servidor de tu
aplicación. Guarda la clave en la configuración segura y evita incluirla
en el navegador, URLs, código fuente o registros.

## Primera consulta

Define las variables `IMPAKT_BASE_URL` y `IMPAKT_API_KEY` en tu entorno.
Usa la URL base sin barra final ni sufijo `/api`.

```bash
curl --fail-with-body -sS \
  -H "x-api-key: ${IMPAKT_API_KEY}" \
  -H "Accept: application/json" \
  "${IMPAKT_BASE_URL}/api/v1/licitaciones/catalog"
```

En las referencias, `<BASE_URL>` y `<API_KEY>` representan esos mismos datos.
La clave sirve para noticias, tendencias, prensa, portadas y licitaciones.
`GET /api/cobertura` se puede consultar sin clave.

## Límites y reintentos

- Cada clave admite hasta **60 solicitudes en cualquier ventana de 60 segundos**
  y una ráfaga de hasta **10**. El cupo de ráfaga se recupera a razón de una
  solicitud por segundo. Las rutas y los procesos que usan la misma clave
  comparten este límite.
- Ante un `429`, espera los segundos indicados en `Retry-After` y repite la
  misma solicitud. Para noticias, conserva el último cursor guardado.
- Si falla la conexión o recibes un `5xx`, reintenta un número acotado de veces
  con esperas crecientes. Si recibes un `403`, comprueba la clave antes de reintentar.

## Respuestas

| HTTP | Significado |
|---|---|
| `200` | Consulta correcta. El resultado puede estar vacío |
| `400` | Modo, filtro, cursor o combinación de parámetros inválidos |
| `403` | Clave ausente, incorrecta o revocada |
| `404` | Detalle o portada no disponible |
| `410` | Cursor vencido o fuera de vigencia. Reinicia la sincronización |
| `422` | Parámetro inválido o fuera de rango |
| `429` | Límite excedido. Respeta `Retry-After` |
| `503` | Servicio temporalmente no disponible |

Los errores suelen incluir `detail` como texto o arreglo. Admite campos
opcionales con `null` y arreglos vacíos. Para fechas con hora usa ISO 8601
con zona horaria. Para soporte comparte la ruta, el estado y la hora del fallo,
omitiendo la clave, los cursores y el contenido recibido.
