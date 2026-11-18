# Habilitación

Envíe a **equipo@impaktmedia.cl**:

- Empresa y contacto técnico.
- Datos que necesita: licitaciones, noticias, tendencias, cobertura o prensa.
- Sistema donde los integrará y uso previsto.
- Filtros, frecuencia de consulta y volumen estimado.
- Fecha objetivo de inicio.

Impakt confirma el alcance, la dirección de conexión y las condiciones de consumo. Las credenciales aplicables se entregan por un canal seguro.

Su equipo puede preparar las solicitudes y el almacenamiento con los ejemplos de la guía. Durante la habilitación se comprueban conectividad, datos recibidos, filtros, paginación y manejo de errores.


## Transición pendiente a claves individuales

Antes de activar la nueva versión, coordinar con Impakt la sustitución de la
clave anterior de licitaciones y la fecha del cambio. No habrá aceptación legacy.
Configurar la clave nueva en el servidor y probar todas las rutas necesarias.
La clave no se recupera posteriormente: si se pierde, se emite otra y se revoca
la anterior. Los límites se comparten entre procesos que usen la misma clave.

Para noticias, comprobar upsert por ID/versión, persistencia antes de confirmar
cursor, reintentos y respuesta 429/Retry-After. Una clave no se coloca en URLs,
navegadores, tickets ni logs. Esta documentación es preparación local: no indica
que ya haya ocurrido la activación productiva.
