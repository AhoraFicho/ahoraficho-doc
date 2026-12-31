---
layout: default
title: Banco de horas extras
nav_order: 10
has_children: false
permalink: /modulos/banco-horas/
---

# Módulo de Banco de horas extras
{: .no_toc }

Los empleados acumulan las horas trabajadas de más y pueden compensarlas con días libres o compensación económica.
{: .fs-6 .fw-300 }

{: .note }
> **Módulo opcional**: Solo disponible si tu empresa tiene el módulo de **Banco de horas extras** activado.

---

## ¿Qué es el banco de horas extras?

El **banco de horas extras** (también "bolsa de horas") registra automáticamente las horas que cada empleado trabaja por encima de su horario (y también los débitos, si se trabaja de menos). Esas horas se acumulan en una **bolsa** — que puede tener **fecha de caducidad** o quedarse **sin caducidad**, según configure tu empresa — y se pueden compensar de dos formas:

- 🗓️ **Día compensatorio**: tomarte un día (o unas horas) libres gastando horas del banco
- 💶 **Compensación económica**: solicitar el pago de las horas acumuladas

Según la configuración de la empresa, puede permitir ambas opciones, solo días o solo compensación económica.

---

## Para el empleado: "Mi bolsa de horas"

Ve a **"Mi Trabajo" → "Mi bolsa de horas"**. Verás:

### Tu saldo

- **Acumuladas**: horas extras registradas
- **Disfrutadas**: horas ya compensadas con días
- **Pagadas**: horas ya compensadas económicamente
- **Horas debidas**: saldo negativo (horas debidas a la empresa)
- **Caducidad**: fecha límite de las horas acumuladas; si tu empresa configura la bolsa **sin caducidad**, verás el texto **«Sin caducidad»**
- **Multiplicador de compensación** (si aplica): el coste en horas de un día compensatorio puede ser mayor que 1 (ej: x1,5)

### Solicitar día compensatorio

Los días compensatorios se piden como una ausencia más, desde **"Mi Trabajo" → "Mis ausencias"**, eligiendo el tipo **"Compensatorio"** (también puede crearlo directamente un **Administrador** desde **"Bolsa horas extras"**).

1. En **"Mis ausencias"**, selecciona el día en el calendario: se abre el formulario **"Nueva petición"**
2. Elige el tipo **"Compensatorio"**
3. Indica la **duración**: déjala **sin duración** para un día completo (se descuenta la jornada de tu horario de ese día) o elige los minutos sueltos que vas a disfrutar
4. Añade un motivo (opcional) y pulsa **"Guardar"**

La solicitud sigue el **flujo normal de aprobación** de ausencias: la aprueba tu responsable. Al aprobarse, las horas se descuentan de tu bolsa automáticamente.

{: .important }
> En **"Mi bolsa de horas"** ya no hay botón para pedir el día: desde esa pantalla solo se solicita la **compensación económica**. El saldo se comprueba al aprobar la ausencia: si no alcanza, el responsable ve un aviso y las horas no se descuentan.

### Solicitar compensación económica

1. Pulsa **"Solicitar compensación económica"**
2. Indica los **minutos a compensar** (máximo: tu saldo disponible)
3. Envía la solicitud

La solicitud queda **pendiente** y será aprobada o rechazada por un **Administrador**. Las horas solo se descuentan cuando se aprueba. Verás el estado (y el motivo del rechazo, si lo hay) en la sección **"Mis solicitudes económicas"**.

### Historial de movimientos

Cada movimiento del banco (acumulación, compensación, pago, ajuste) queda registrado con fecha, tipo, minutos y observaciones.

- **Día compensatorio**: muestra en **"Día referencia"** la **fecha de la ausencia** disfrutada (el día libre que compensa), tanto en tu bolsa como en el detalle de administración.
- **Trazabilidad FIFO**: al compensar o pagar, el sistema consume primero los movimientos **más antiguos** (por día de referencia), **incluyendo los ajustes manuales** positivos. El movimiento consumido pasa a estado **"Compensada"** o **"Pagada"**; si solo se usa una parte, el resto queda **"Pendiente"**.

---

## Para el Manager/Administrador: "Bolsa horas extras"

Menú **"Reportes" → "Bolsa horas extras"** (Administradores y SuperAdmin):

- **Tarjetas de equipo**: horas disponibles, horas debidas, saldo neto y solicitudes económicas pendientes
- **Solicitudes económicas**: aprobar (✓) o rechazar (✗) con motivo
- **Tabla por empleado**: saldo neto (primera columna, la cifra principal) / acumuladas / disfrutadas / pagadas / debidas / caducidad
- **Acciones por empleado**: crear día compensatorio, **editar la caducidad** de la bolsa, **reconciliar** el saldo con los fichajes reales, **marcar horas como pagadas** (parcial o totalmente)
- **Registro manual**: añadir ajustes manuales de minutos
- Filtros por departamento, trabajador y año

---

## Cómo se acumulan las horas

- El sistema compara cada día los **fichajes reales** con el **horario** del empleado
- Las horas por encima del horario se acumulan como horas extras (con el multiplicador y umbrales configurados)
- Los cambios de fichaje aprobados **recalculan** el banco del día afectado
- Crear, editar o **eliminar fichajes desde la gestión de fichajes** también recalcula automáticamente la bolsa del día, de forma que la bolsa nunca se queda descuadrada
- La acumulación puede incluir ajustes automáticos (reconciliación) para corregir desviaciones

{: .important }
> **Ausencias y bolsa**: las ausencias aprobadas de un tipo que **cuenta como tiempo efectivo** (permisos retribuidos, teletrabajo, citas...) cubren solo la parte de la jornada que el trabajador no fichó: lo que falte resta y, si ese día fichó la jornada completa, la ausencia no añade horas extras. Los días **compensatorios** (pagados con la bolsa) computan enteros, porque su coste ya se descuenta aparte. Las ausencias aprobadas de un tipo que **no cuenta como tiempo efectivo** (permisos sin sueldo, asuntos propios...) no perdonan el horario del día: si el trabajador no cubre la jornada, la bolsa registra el tiempo no trabajado como horas negativas. Las **vacaciones** y los tipos marcados como **"No cuenta para la jornada"** son días neutros que no generan ni positivos ni negativos.

{: .note }
> **Festivos, días de descanso y días sin horario**: en esos días todo lo fichado cuenta como **positivo** (el horario del día es 0); nunca se generan horas negativas, ni aunque se fiche poco. Un trabajador **sin horario asignado** también acumula en positivo lo que fiche. Además, los días con **fichajes incompletos** (una entrada sin su salida) no registran nada hasta corregirse. Este criterio es el mismo que muestran los reportes como "Diferencia Ajustada", de modo que la bolsa y los reportes siempre cuadran.

{: .note }
> **Media jornada de vacaciones**: la bolsa procesa el día con la jornada de la parte trabajada (mañana o tarde según el corte del horario), igual que el informe mensual.

{: .note }
> **Periodos de contratación**: la bolsa solo calcula los días en los que el trabajador está contratado: si tiene periodos de contratación, los comprendidos en alguno de ellos (inicio y fin incluidos); si no tiene ninguno, desde su fecha de alta. Antes del alta, entre dos contratos o después de un contrato temporal cerrado no se generan horas negativas, y el **reset y recálculo** elimina las acumulaciones de esos días.

{: .note }
> **Pausa de comida solo en jornadas de 6 horas o más**: el descuento de pausa configurado en el horario se aplica cuando el día suma 6 horas o más de fichajes. En jornadas más cortas (por ejemplo, compensar media jornada y fichar solo la otra mitad) no se llegó a hacer la comida y las horas fichadas cuentan íntegras: el día compensado no arrastra una hora de comida fantasma ni genera horas negativas falsas.

{: .note }
> **Sin pausa en los días sin horario**: el descuento de pausa de un horario no debe configurarse en los días que no tienen horario (por ejemplo sábado y domingo en un horario de lunes a viernes). En esos días todo lo fichado cuenta como extra íntegro, sin restar la comida. Las pausas que en versiones anteriores se copiaron a los días sin horario se eliminan automáticamente al actualizar la plataforma.

{: .note }
> **Turnos que empiezan a las 00:00**: si el horario de un día empieza a medianoche (ej. turno nocturno 00:00-08:00), esas horas cuentan como jornada normal. Solo se acumulan como extras las horas que superen el horario del día, igual que en cualquier otro turno.

---

## Marcar horas como pagadas

Desde **"Reportes" → "Bolsa horas extras"**, con el botón de pago por empleado, se abre un modal con **dos fechas**:

- **Fecha de referencia de las horas** (opcional): el día al que corresponden las horas. El sistema **valida que a esa fecha existiera saldo suficiente**; así no se pueden pagar horas que aún no se habían generado.
- **Fecha de pago** (opcional): la fecha real en la que se pagaron (ej. la del nomina). Ninguna fecha puede ser futura, y la fecha de pago no puede ser anterior a la fecha de referencia.

Si no se indica ninguna fecha, el pago se valida contra el saldo actual y se registra hoy.

{: .important }
> Al pagar, además de la fila negativa de tipo **"Pagada"** que descuenta el saldo, los movimientos positivos originales consumidos (días **"Acumulado"** o **"Ajuste manual"**) quedan marcados como consumidos: es solo la traza de qué día concreto se pagó. El descuento real es siempre la fila negativa.

---

## Días ya pagados o compensados que cambian después

Lo que ya está **pagado** o ya se ha **disfrutado** como día compensatorio no se reescribe nunca. Pero si después cambian los datos de ese día (se corrige un fichaje, se modifica su horario o se aprueba una ausencia), al recalcularlo la bolsa ajusta automáticamente la diferencia con un movimiento propio del día, reconocible por su observación: **«Regularización del dd/mm: día ya pagado o compensado cuyos datos cambiaron después»**.

- Si el día quedó **por debajo** de lo que constaba (por ejemplo, una salida corregida a una hora anterior), la diferencia aparece como **horas debidas**.
- Si quedó **por encima**, la diferencia aparece como **horas extras pendientes**, listas para compensar o pagar.
- Recalcular otra vez sin cambios no genera movimientos duplicados.
- Si un administrador **anuló a mano** algún movimiento del día, ese día respeta la decisión y no se regulariza.
- Para revertir una regularización usa **anular**, no eliminar: un movimiento eliminado volvería a generarse en el siguiente recálculo del día.

Los informes diario, semanal y mensual muestran estos días con la diferencia real de sus fichajes, así que vuelven a cuadrar con la bolsa.

{: .note }
> Editar un horario (bloques o pausa) se aplica a partir de ese momento: los días ya calculados no se recalculan solos. Para aplicar el cambio a días anteriores usa **"Reset y recálculo"** con el rango de fechas.

---

## Corregir movimientos: anular o eliminar

Desde el detalle de una bolsa (**"Reportes" → "Bolsa horas extras" → detalle de un trabajador**), cada movimiento muestra acciones en la primera columna:

### Anular movimiento (Administradores y SuperAdmin)

- El botón de **anular** (flecha de vuelta) crea un movimiento inverso que compensa el original y pide indicar un **motivo**
- El movimiento original pasa a estado **"Anulada"** y deja de contar, pero se conserva para auditoría
- La **contrapartida** de la anulación aparece como **"Anulada"** (con el movimiento que cancela al pasar el cursor): no es una deuda, un consumo ni unas horas nuevas, solo el marcador que cancela al original. **Ninguno de los dos movimientos cuenta** en el saldo de la bolsa ni en los totales de los informes: anular deja el saldo exactamente como estaba antes del movimiento anulado
- Es la opción recomendada para corregir pagos, consumos o acumulaciones dejando traza

### Eliminar movimiento (solo SuperAdmin autorizado)

- El botón de **eliminar** (papelera) borra el movimiento **definitivamente**, junto con sus anulaciones asociadas si las tiene, y recalcula los totales de la bolsa al momento
- Pide indicar un **motivo**, que queda registrado en la auditoría
- No está disponible para movimientos de **día compensatorio** (se corrigen eliminando la ausencia correspondiente) ni para movimientos que ya tienen consumos o pagos vinculados
- Úsalo solo para limpiar registros erróneos sin recorrido (por ejemplo, acumulaciones generadas por fichajes que luego se borraron)
- Las **regularizaciones** de días ya pagados o compensados no deben eliminarse: si los datos del día siguen siendo distintos, volverían a generarse al recalcularlo. Para anularlas usa **anular**

{: .warning }
> Eliminar un movimiento **no se puede deshacer**. Si necesitas conservar la traza del error, usa **anular** en su lugar.

### Reconciliar

- El botón **"Reconciliar"** comprueba que los totales de la bolsa coinciden con sus movimientos y corrige cualquier discrepancia
- También completa el **día de referencia** de los días compensatorios antiguos que no lo tenían, usando la fecha de la ausencia que compensan
- Si el problema son acumulaciones ligadas a fichajes ya eliminados, gestiona los fichajes o elimina el movimiento directamente: reconciliar solo aritmética de totales, no recalcula días

---

## Preguntas frecuentes

### ¿Las horas extras caducan?

Depende de cómo lo configure tu empresa: una bolsa puede tener **fecha de caducidad** (visible en tu saldo; úsalas antes de que venzan) o quedar **sin caducidad** y no perderse nunca. El Administrador puede cambiar la caducidad de una bolsa en cualquier momento desde **"Bolsa horas extras"** (icono de lápiz), incluso quitarla del todo marcando **"Sin caducidad"**.

{: .note }
> Si una bolsa ya ha caducado, editar su fecha **no la reactiva**: el Administrador debe primero **anular el movimiento de caducidad** desde el detalle de la bolsa y después ajustar la fecha.

### ¿Un día compensatorio cuesta lo mismo que las horas que tengo?

Un día completo cuesta **la jornada de tu horario para ese día**, calculada con el horario que tengas vigente en la fecha elegida: por ejemplo, 7h35 en un horario de 8:30 a 16:35 con 30 minutos de pausa, no una jornada fija de 8 horas. Elige un día con horario: en un día sin horario (un descanso) no hay jornada que compensar y no se descuenta nada.

- Si lo pides desde **"Mis ausencias"** sin duración, ese es el coste: la jornada de tu horario.
- Si lo crea un Administrador desde **"Bolsa horas extras"**, se aplica además el **multiplicador** configurado por tu empresa (ej: con x1,5, un día de 8h cuesta 12h de banco) y el coste se muestra en el formulario antes de crearlo.

### ¿Quién aprueba cada tipo de solicitud?

- **Días compensatorios**: tu responsable, por el flujo normal de ausencias
- **Compensación económica**: un Administrador

### ¿Puedo solicitar medio día compensatorio?

Sí: al pedir la ausencia de tipo **Compensatorio**, indica la **duración** en minutos (por ejemplo, 240 para media jornada). Si la dejas sin duración se descuenta el día completo.

### Se eliminaron fichajes de un día y la bolsa quedó con horas de más, ¿qué hago?

Desde la versión actual, crear, editar o eliminar fichajes desde la gestión de fichajes recalcula la bolsa del día automáticamente. Si tienes movimientos antiguos que quedaron huérfanos por fichajes ya borrados, un **SuperAdmin** puede **eliminarlos directamente** desde el detalle de la bolsa (o anularlos), y la bolsa quedará cuadrada.

---

## ¿Necesitas ayuda?

- 📧 Email: soporte@ahoraficho.es
- 💬 [Preguntas Frecuentes](/preguntas-frecuentes/)

---

## Guías relacionadas

- 👉 [Solicitar Vacaciones (tipo Compensatorio)](/guias-por-rol/empleado/solicitar-vacaciones/)
- 👉 [Módulo de Fichajes](/modulos/fichajes/)
- 👉 [Reporte de Impuntualidades](/reportes/reporte-impuntualidades/)
- 👉 [AhoraFicho IA](/modulos/asistente-ia/)
