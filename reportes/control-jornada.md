---
layout: default
title: Control de Jornada
parent: Reportes
nav_order: 6
---

# Control de Jornada
{: .no_toc }

Informe diseñado para responder a dirección, de un vistazo y con datos exportables, a dos preguntas concretas: **¿quién entra más tarde de lo que le corresponde?** y **¿quién para para comer menos de lo debido?** Se calcula en vivo a partir de los fichajes reales, comparando cada trabajador con **su propio horario**, sin importar los horarios distintos entre personas.
{: .fs-6 .fw-300 }

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ¿Qué es el Control de Jornada?

Es un informe con dos pestañas que se calcula directamente sobre los fichajes del período:

- **Entradas tardías**: primera entrada de cada trabajador comparada con la hora de entrada de **su horario** ese día, con un margen de tolerancia configurable.
- **Pausas**: tiempo real que cada trabajador está fuera entre la salida y la vuelta de comer, con un umbral para marcar las pausas bajas.

{: .important }
> Este informe **ignora la flexibilidad configurada en los horarios**. Si tus horarios tienen una flexibilidad grande (por ejemplo, 120 minutos), el informe de [Impuntualidades](/reportes/reporte-impuntualidades/) no registra retrasos porque nadie supera su hora + flexibilidad. El Control de Jornada mide el retraso real sobre la hora del horario, de modo que sí detecta quién entra después de la hora prevista.

---

## Acceder al informe

1. Inicia sesión como **Administrador**, **Manager** o **Validador**
2. Ve al menú lateral, sección **"Reportes"**
3. Selecciona **"Control de jornada"**

## Filtros comunes

| Filtro | Descripción |
|--------|-------------|
| **Departamento** | Todos los departamentos accesibles o uno concreto |
| **Trabajador** | Todos o un empleado concreto |
| **Fecha desde / hasta** | Rango del informe (por defecto, los últimos 15 días) |
| **Margen de retraso (min)** | Solo se listan las entradas que superan la hora de su horario en más de este margen (0 = cualquier minuto de retraso) |
| **Umbral de pausa (min)** | Las pausas por debajo de este umbral se marcan como bajas (por defecto 45) |
| **Mostrar todas las pausas** | Muestra también las pausas correctas, no solo las bajas |

Pulsa **"Filtrar"** para aplicar; ambas pestañas se actualizan con el mismo período.

---

## Pestaña: Entradas tardías

Una fila por trabajador y día cuya primera entrada supere el margen configurado:

| Columna | Contenido |
|---------|-----------|
| **Fecha** | Día del retraso |
| **Trabajador** | Nombre completo y email |
| **Departamento** | Departamentos del trabajador |
| **Horario** | Horario aplicado ese día (respeta cambios de horario históricos) |
| **Hora esperada** | Hora de entrada de su horario, **sin aplicar flexibilidad** |
| **Entrada** | Hora real de la primera entrada del día |
| **Retraso (min)** | Minutos de retraso sobre su hora esperada |

La tabla se ordena por retraso descendente, así que los casos más graves aparecen primero.

{: .note }
> Cada trabajador se mide contra **su propio horario**: si uno entra a las 8:00 y otro a las 9:30, ambos se evalúan contra su hora. Si un día no tiene horario asignado (descanso), no se evalúa.

## Pestaña: Pausas

Una fila por trabajador y día con pausa real detectada (o sin salida a comer en jornadas largas):

| Columna | Contenido |
|---------|-----------|
| **Fecha** | Día de la pausa |
| **Trabajador** | Nombre completo y email |
| **Departamento** | Departamentos del trabajador |
| **Entrada** | Primera entrada del día |
| **Salida a comer** | Fin del primer tramo de fichajes |
| **Vuelta** | Inicio del segundo tramo |
| **Pausa (min)** | Total de minutos fuera (suma de los huecos entre tramos; si salió varias veces, se suman todas) |
| **Trabajado** | Tiempo bruto trabajado ese día |
| **Estado** | **Bajo umbral** (rojo), **Correcta** (verde) o **Salida sin registrar** (gris) |

El estado se determina así:

- **Bajo umbral**: la pausa real es menor que el umbral configurado (por ejemplo, 45 minutos).
- **Correcta**: la pausa alcanza el umbral (visible activando "Mostrar todas las pausas").
- **Salida sin registrar**: el día tiene una jornada larga (6 horas o más) pero **solo un tramo de fichajes**: el trabajador no fichó la salida a comer ni la vuelta. Su pausa cuenta como 0 minutos y también se marca.

{: .tip }
> La pausa se mide con los **fichajes reales**: es el tiempo entre la salida fichada y la siguiente entrada. Por eso es fundamental que los trabajadores fichen la salida y la vuelta de comer; si no lo hacen, el día aparece como "Salida sin registrar".

Por defecto la pestaña muestra solo las pausas bajo el umbral; activa **"Mostrar todas las pausas"** para ver también las correctas y verificar el cumplimiento del resto de la plantilla.

---

## Exportar a Excel

Cada pestaña tiene su propio botón de **exportación a Excel** (icono verde junto a los controles de la tabla). El fichero exportado incluye todas las filas visibles con los filtros aplicados, listo para adjuntar en el reporte a dirección.

---

## Diferencias con el Reporte de Impuntualidades

| Aspecto | Control de Jornada (entradas tardías) | Reporte de Impuntualidades |
|---------|----------------------------------------|----------------------------|
| **Referencia** | Hora de entrada del horario, **sin flexibilidad** | Hora del horario + flexibilidad configurada |
| **Margen** | Margen configurable en el propio informe (por consulta) | Margen fijo de registro configurado en la plataforma |
| **Flexibilidad de horarios grandes** | No la aplica: detecta retrasos aunque el horario sea muy flexible | La aplica: con flexibilidades grandes no registra nada |
| **Notificaciones** | No notifica (informe de consulta) | Puede notificar a los managers |
| **Fuente** | Calculado en vivo desde los fichajes | Registros históricos generados al fichar |

{: .tip }
> **Regla práctica**: para el control de cumplimiento diario y reportes a dirección, usa el **Control de Jornada**. Para el seguimiento histórico con severidades y notificaciones a managers cuando los horarios tienen flexibilidades razonables, usa las [Impuntualidades](/reportes/reporte-impuntualidades/).

---

## Preguntas frecuentes

### ¿Por qué el informe de Impuntualidades no registra nada y este sí?

Los horarios de tu empresa probablemente tienen una flexibilidad grande (por ejemplo, 120 minutos). Las Impuntualidades solo registran entradas posteriores a la hora del horario **más esa flexibilidad**, así que nadie la supera. El Control de Jornada compara con la hora del horario **sin flexibilidad** y además permite fijar el margen en cada consulta.

### ¿Cuenta el tiempo de pausa si el trabajador sale varias veces?

Sí: la columna "Pausa (min)" suma todos los huecos entre tramos de fichajes del día (pausa de comida, pausas cortas, etc.).

### ¿Qué pasa si un trabajador olvida fichar la salida a comer?

El día aparece con estado **"Salida sin registrar"**, su pausa cuenta como 0 minutos y queda marcada. Corrige o completa los fichajes desde la Gestión de Fichajes si la jornada real fue distinta.

### ¿Puedo exportar el informe?

Sí, cada pestaña se exporta a Excel con su botón correspondiente, respetando los filtros aplicados.

---

## Guías relacionadas

- 👉 [Reporte de Impuntualidades](/reportes/reporte-impuntualidades/)
- 👉 [Reporte Mensual](/reportes/reporte-mensual/)
- 👉 [Resumen Diario por Departamento](/reportes/resumen-diario-departamento/)
- 👉 [Gestión de Fichajes (Administrador)](/modulos/fichajes/)
