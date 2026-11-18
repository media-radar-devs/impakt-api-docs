# Conexión y uso

Contrato de próxima activación, preparado localmente. Coordinar la transición
antes de cambiar las consultas productivas. Realice consultas desde el servidor
de su aplicación; no exponga la clave en el navegador, URLs ni registros.

## Autenticación

| Consultas | Autenticación |
|---|---|
| Noticias, tendencias, prensa, portadas y licitaciones (abiertas y v1) | `x-api-key: <API_KEY>` individual |
| `/api/cobertura` | Pública |

Una clave individual da acceso a toda la API comercial y puede revocarse.
La clave anterior de licitaciones deja de ser válida al activar esta versión;
no se conserva una excepción legacy. El consumidor debe recibir y configurar
su clave nueva por un canal seguro antes del cambio coordinado.

```http
GET <BASE_URL>/api/v1/licitaciones/catalog
Accept: application/json
x-api-key: <API_KEY>
```

Las credenciales de usuario del dashboard son independientes: su JWT no
reemplaza una clave comercial, ni una clave comercial permite leer feeds
privados de otros usuarios. No utilizar user_id en integraciones comerciales.

## Límites y reintentos

- Máximo 60 solicitudes aceptadas por clave en cualquier ventana de 60 segundos,
  sumando todos los productos, rutas e instancias del servicio.
- Hasta 10 solicitudes juntas; el presupuesto de ráfaga se recupera a una por
  segundo, sin superar el máximo de la ventana. No hay máximo diario de noticias.
- Al exceder, `429` con header `Retry-After` en segundos. Esperar lo indicado y
  repetir la misma consulta y cursor; la respuesta de límite no contiene una
  nueva página. Las solicitudes rechazadas por límite no consumen más cupo.
- Una solicitud autenticada que llega a la consulta cuenta aunque después
  devuelva un error de parámetros o del servicio.
- Ante red o `5xx`, usar reintentos limitados con espera creciente. Ante 403,
  comprobar la credencial; no reintentar en bucle. Un 503 no habilita acceso
  alternativo sin clave.

## Consumo de datos

Enviar fechas como YYYY-MM-DD y fechas/horas ISO 8601, con zona horaria cuando
corresponda. Especificar día para procesos diarios: el valor predeterminado usa
la fecha del servidor. Admitir campos opcionales null y arreglos vacíos.

En licitaciones, usar limit/offset y guardar por external_id/CodigoExterno. El
contrato completo y sus campos se conserva; sin limit se entregan todos los
coincidentes. En noticias, usar [sincronización](noticias.md) para obtener todo:
guardar por id/version y confirmar cursor solo tras persistir cada página.

## Errores y caché

| HTTP | Significado |
|---|---|
| 200 | Consulta correcta, posiblemente vacía |
| 400 | Modo, filtro, cursor o combinación de parámetros inválidos |
| 403 | Clave ausente, incorrecta o revocada |
| 404 | Detalle o portada no disponible |
| 410 | Cursor expirado/incompatible; reiniciar sincronización por ID |
| 422 | Parámetro inválido o fuera de rango |
| 429 | Límite excedido; respetar Retry-After |
| 503 | Verificación de acceso/configuración temporalmente no disponible |
| Otros 5xx | Error de servicio |

Los errores incluyen detail como texto o arreglo; admitir también errores en
texto. Para soporte conservar ruta, estado HTTP y hora, nunca la clave.
JSON autenticado usa caché privada sin almacenamiento compartido. Portadas
conservan una hora de caché, ahora privada y separada por x-api-key. Revocar
impide nuevas consultas autorizadas; no elimina copias ya descargadas.
