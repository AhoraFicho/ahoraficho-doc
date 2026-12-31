---
layout: default
title: API de festivos y calendarios laborales
parent: Administrador
grand_parent: Guías por Rol
nav_order: 15
permalink: /guias-por-rol/administrador/api-calendarios/
---

# API de festivos y calendarios laborales
{: .no_toc }

Para preparar la nómina de un mes, consulta el calendario colectivo. Incluye una fila por trabajador con su resumen (`summary`) y un elemento en `days` por cada fecha, incluso si nadie ha fichado.

## Configurar los permisos

1. Como administrador, entra en **Configuraciones → API externa** y edita la credencial de la integración.
2. Conserva los permisos que ya utiliza y añade `free-days:read` para consultar festivos por centro y `work-calendars:read` para los calendarios. Guarda los cambios. La clave actual sigue siendo válida.
3. Envía la clave en la cabecera `X-AF-API-Key` de cada solicitud HTTPS. Puedes consultar los parámetros y respuestas en `/scalar/external` de tu dominio.

## Consultas de lectura

Todas las rutas usan `GET` y comienzan por `/api/external/v1`. Las fechas tienen el formato `AAAA-MM-DD` e incluyen ambos extremos.

| Ruta | Uso |
|---|---|
| `/free-days` | Festivos por `from`, `to`, `buildingId`, `buildingExternalId` y `freeDayType` (`Nacional`, `Autonomico` o `Local`). Todos los filtros son opcionales. |
| `/free-days/{id}` | Detalle de un festivo y su centro. |
| `/workers/{id}/calendar` | Calendario individual por identificador interno. |
| `/workers/by-external-id/{externalId}/calendar` | Calendario individual por código externo. |
| `/work-calendars` | Calendarios colectivos por trabajador, departamento o centro. |

En los calendarios son obligatorios `from` y `to`. El máximo es de 366 días por consulta individual y 31 por consulta colectiva. Un intervalo incorrecto devuelve `400`.

Los listados aceptan `page` (desde 1) y `pageSize` (50 por defecto, máximo 200). Lee `items` y avanza hasta `totalPages`. En la consulta colectiva se pagina por trabajador. Puedes combinar `workerId`, `workerExternalId`, `departmentId`, `departmentExternalId`, `buildingId`, `buildingExternalId` y `enabled`. Omite `enabled` para incluir también a personas desactivadas.

## Ejemplo: cierre de diciembre

```http
GET /api/external/v1/work-calendars?from=2026-12-01&to=2026-12-31&includeAccessEntries=true&includeAbsences=true&page=1
X-AF-API-Key: <clave de la integración>
```

| Opción | Permiso adicional | Datos |
|---|---|---|
| `includeAccessEntries=true` | `access-entries:read` | Número de fichajes, pares completos y minutos brutos (`workedMinutes`). |
| `includeAbsences=true` | `absences:read` | Ausencia seleccionada, aprobación y minutos teóricos tras aplicar ausencias (`theoreticalMinutes`). |
| Ambas | Ambos | Incluye además los minutos efectivos (`effectiveMinutes`). |

Las dos opciones están desactivadas por defecto. Si falta un permiso solicitado, la API devuelve `403 insufficient_scope`. Un valor nulo en los minutos opcionales indica que no se han solicitado los datos necesarios.

Para distinguir un festivo de una posible incidencia, lee `dayType` antes de interpretar los minutos:

- `free_day`: si el 8 de diciembre es festivo y no hay fichajes, `scheduledMinutes` y `workedMinutes` valen 0 al solicitar fichajes. `freeDays` detalla los centros afectados. Basta con que sea festivo en uno de los centros vinculados a los departamentos del trabajador. El día cuenta una sola vez, incluso si filtras por centro.
- `working_day`: comprueba `hasApprovedAbsence` y `absence` antes de marcar una falta de actividad. Un día completo de vacaciones aprobadas conserva la planificación original y deja los minutos teóricos a cero.
- `rest_day`: el horario prevé descanso.
- `no_schedule`: falta un horario aplicable.
- `not_employed`: la fecha queda fuera del periodo de contratación.

Consulta también cómo [configurar los días festivos](/guias-por-rol/administrador/dias-festivos/).
