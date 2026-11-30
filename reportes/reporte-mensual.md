---
layout: default
title: Reporte Mensual
parent: Reportes
nav_order: 5
---

# Reporte Mensual
{: .no_toc }

Genera el informe mensual completo de fichajes por empleado, ideal para el cálculo de nóminas, auditorías internas y cumplimiento normativo. Es el mismo sistema que el Informe para Inspección de Trabajo, pero orientado a usos internos.
{: .fs-6 .fw-300 }

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ¿Qué es el Reporte Mensual?

Es un **informe completo en PDF o Excel** que contiene todos los fichajes de un empleado (o departamento) durante un mes (o un año entero). A diferencia de las exportaciones oficiales de inspección (que se generan desde la Gestión de Fichajes), el reporte mensual está pensado para uso interno:

- 💰 **Cálculo de nóminas**: Verificar horas trabajadas para el pago mensual
- 📊 **Auditorías internas**: Documentar el cumplimiento horario
- 📝 **Archivo histórico**: Conservar registros mensuales como respaldo
- 📧 **Comunicación con empleados**: Enviar a cada trabajador su resumen mensual
- 🔍 **Revisión de RRHH**: Analizar cumplimiento individual

{: .tip }
> **Buena práctica**: Genera y archiva el reporte mensual de cada empleado al finalizar cada mes. Esto te ahorrará tiempo si necesitas consultar datos históricos.

---

## Generar el Reporte Mensual

### Paso 1: Acceder al módulo de reportes

1. Inicia sesión como **Administrador** o **Manager**
2. Ve al menú lateral y haz clic en la sección **"Reportes"**
3. Selecciona **"Reporte mensual"**

![Acceso a reportes mensuales](/assets/images/placeholder-acceso-reporte-mensual.png)

{: .note }
> El **Reporte mensual** es un informe de uso interno (nóminas, archivo, comunicación con el empleado). Para el documento oficial de inspección, ver [Informe para Inspección de Trabajo](/reportes/informe-inspeccion-trabajo/), que se exporta desde **"Empresa" → "Gestión de Fichajes"**.

### Paso 2: Seleccionar el empleado

1. En el desplegable **"Empleado"**, busca y selecciona el trabajador
2. Los empleados aparecen ordenados alfabéticamente
3. Se muestra: Nombre completo - ID de empleado

![Seleccionar empleado](/assets/images/placeholder-seleccionar-empleado-mensual.png)

### Paso 3: Seleccionar el período

**Para un mes específico:**
1. Elige el **año** (últimos 5 años disponibles)
2. Elige el **mes** concreto (enero a diciembre)

**Para el año completo:**
1. Elige el **año**
2. Selecciona **"Todos"** en el desplegable de mes

![Seleccionar período](/assets/images/placeholder-periodo-mensual.png)

{: .important }
> **El informe nunca incluye el día en curso ni días futuros.** Si generas el reporte de un mes todavía abierto (por ejemplo, octubre generado el día 26), el PDF llega hasta el día anterior. Una jornada sin cerrar contaría como déficit completo y falsearía los totales; genera la versión final el mes siguiente.

{: .warning }
> **Informe anual**: Si seleccionas "Todos", el PDF incluirá los 12 meses del año. Será un documento extenso (puede tener más de 20 páginas).

### Paso 4: Añadir observaciones (opcional)

Puedes incluir comentarios que aparecerán al final del PDF:

**Ejemplos de observaciones útiles:**
- "Para nómina de diciembre 2024"
- "Incluye período de formación del 10 al 15"
- "Empleado con reducción de jornada autorizada"
- "Período con baja médica del 20 al 25"

### Paso 5: Elegir el formato y descargar el informe

1. En el desplegable **"Formato"**, elige **PDF** (por defecto) o **Excel**
2. Haz clic en **"Descargar Informe"**
3. Según el formato:
   - **PDF**: se abre en una **pestaña nueva**, con el visor de PDF de tu navegador o de tu dispositivo; desde el visor puedes hacer zoom sobre el documento y guardarlo en tu sistema
   - **Excel**: el archivo **.xlsx se descarga directamente** a tu equipo

![Descargar informe mensual](/assets/images/placeholder-descargar-reporte-mensual.png)

{: .tip }
> El archivo se genera con nombre descriptivo: `Informe_[ID de empleado]_[Mes][Año].pdf` (o `.xlsx` si elegiste Excel) para facilitar su organización.

{: .note }
> En la **app móvil**, la pestaña nueva del PDF se abre fuera del visor integrado, de modo que puedes ampliar el documento con el lector de PDF que tengas instalado en el teléfono. El enlace de apertura es temporal: si tardas en consultarlo, vuelve a generarlo desde la pantalla del informe.

{: .tip }
> **El Excel replica el informe PDF**: mismas filas por día, columnas Horas Teóricas / Horas Efectivas / Diferencia / Concepto, pares de fichajes (E1, S1...), colores por tipo de día, fila TOTALES con el mismo cuadre y bloque de comentarios. Ambos formatos se generan a partir de los mismos datos.

### Paso 6: Enviar el informe por email (opcional)

Si prefieres enviarlo directamente al trabajador sin descargarlo:

1. Configura el informe como en los pasos anteriores
2. Haz clic en **"Enviar por email"**
3. Se abre una ventana con el **email del trabajador ya rellenado**; puedes cambiarlo por otra dirección si lo necesitas
4. La ventana muestra el **formato seleccionado** en el formulario; el informe se adjunta en ese formato (PDF o Excel)
5. Pulsa **"Enviar"**: el destinatario recibe el informe como **adjunto**

![Enviar informe por email](/assets/images/placeholder-enviar-reporte-mensual-email.png)

{: .note }
> El email se envía con la plantilla corporativa de AhoraFicho e indica quién lo ha enviado. La dirección se precarga con el email del trabajador seleccionado en cada envío y puede modificarse, pero no se guarda para futuros envíos.

---

## Contenido del Reporte Mensual

El PDF generado incluye las siguientes secciones:

### 1. Encabezado

- Logo de tu empresa (si está configurado)
- Nombre de la empresa
- Título: "Informe de Registro de Jornada"
- Período del informe: "Marzo 2024" o "Año 2024"

### 2. Datos del empleado

- **Nombre completo**: Juan Pérez García
- **ID de empleado**: EMP-001
- **Departamento**: Ventas
- **Horario asignado**: Jornada Estándar 9-18h
- **Edificio/Ubicación**: Oficina Madrid Centro

### 3. Tabla de fichajes diarios

Para cada día del período (una fila por día), con las marcas de entrada y salida en columnas separadas (E1, S1, E2, S2...):

| Fecha | Horas Teóricas | Horas Efectivas | Diferencia | Concepto | E1 | S1 |
|-------|----------------|-----------------|------------|----------|------|------|
| 01/10 | 8h | 8h 07m | +00:07 | | 09:12 | 18:19 |
| 08/10 | 8h | 0m | -08:00 | Sin fichajes | | |
| 12/10 | — | — | — | Festivo | | |
| 03/10 | 8h | 8h | 00:00 | Compensatorio (computa como efectivo) | | |
| 03/10 | — | — | -08:00 | Día compensatorio (bolsa) | | |
| 10/10 | 0m | 9h 09m | +09:09 | Trabajado sin horario | 08:54 | 18:03 |

- **Horas Teóricas**: jornada del horario asignado para ese día (descuento de pausa incluido). Siempre numérica; "—" en festivos y vacaciones que no computan.
- **Horas Efectivas**: tiempo real del día: fichajes con la pausa del horario descontada, más la jornada cubierta por ausencias que computan como efectivo. La pausa del horario solo se descuenta cuando ese día se fichan 6 horas o más: en jornadas más cortas no se llegó a hacer la comida y no se resta. Siempre numérica.
- **Diferencia**: efectivas menos teóricas del día, con signo. Muestra "—" solo en los días que están fuera del total (festivos sin fichar, vacaciones neutras y ausencias que cubren la jornada).
- **Concepto**: el motivo del día (ausencia, festivo, sin fichajes, trabajado sin horario, ajuste del banco...). Nunca aparece texto dentro de las columnas de horas.

Al pie de la tabla, la **fila TOTALES** muestra la suma exacta de cada columna, idéntica a la cabecera: el cuadre se verifica de un vistazo, sin sumar a mano.

{: .tip }
> **Cuadre exacto**: las horas se calculan restando las marcas ya mostradas (truncadas a minutos). La resta manual de E1/S1 del PDF da siempre los mismos minutos que el informe, y la suma de la columna Diferencia coincide con la fila TOTALES.

{: .important }
> **Un solo cálculo para todo**: el resumen diario, el resumen semanal, este informe mensual y la bolsa de horas extras usan exactamente el mismo cálculo del día. La Diferencia del PDF cuadra con el detalle día a día, y la **Diferencia según bolsa** cuadra con el saldo pendiente de la bolsa de horas extras del trabajador.

{: .note }
> **Festivos, ausencias y pendientes** (columna Concepto y color de la fila): los festivos van en naranja y no suman horas si no se trabajan. Las **vacaciones** son días neutros: no suman horas teóricas ni mueven la diferencia. Las **ausencias aprobadas que no son vacaciones** (bajas, permisos sin sueldo...) muestran el horario teórico del día y restan su diferencia real, igual que en la bolsa de horas extras. Las **ausencias que computan como efectivo** suman su duración a las Efectivas y muestran su diferencia real: lo que fichajes + duración no cubran del teórico resta (en el informe y en la bolsa), y el exceso suma como overtime. Las **ausencias pendientes de aprobar** van en amarillo y las horas se calculan como un día normal. Los **ajustes del banco** (días compensatorios, pagos, ajustes manuales, anulaciones) van en naranja con su importe con signo en la Diferencia.

### 4. Resumen del mes

En la cabecera del PDF aparecen los totales del período (idénticos a la fila TOTALES del pie):

- **Horas Teóricas**: suma de la jornada teórica de los días computables
- **Horas Efectivas**: suma del tiempo real del período (fichajes con pausa + jornadas cubiertas por ausencias computables)
- **Pausa descontada en el período**: total de pausa restada automáticamente por el horario (solo si hay pausa configurada)
- **Diferencia**: efectivas menos teóricas, más los ajustes del banco, sin ningún umbral
- **Diferencia según bolsa**: la misma diferencia con el criterio de la bolsa de horas extras (umbral de overtime positivo y negativo); coincide con el saldo que la bolsa registrará por el período

Si algún día se trabajó sin horario asignado, el PDF añade el aviso **"Días trabajados sin horario"** y esas filas aparecen resaltadas.

### 5. Ajustes del banco de horas extras

Si el banco de horas extras está activo y el trabajador tiene en el período pagos en nómina, días compensatorios, ajustes manuales (cargas o descuentos) o anulaciones, aparecen como **filas propias con fondo naranja** y su importe con signo, con el motivo y la fecha de registro. Así la Diferencia Real refleja el saldo realmente pendiente, no solo el acumulado por fichajes.

### 6. Observaciones finales

Bloque "Comentarios" con el texto que se introdujo al generar el informe.

---

## Usos principales del Reporte Mensual

### 1. Cálculo de nóminas 💰

**Objetivo**: Verificar las horas trabajadas antes de procesar el pago.

**Proceso:**
1. Genera el reporte de cada empleado al finalizar el mes
2. Compara "Horas trabajadas" con "Horas teóricas"
3. Identifica horas extras (si las hay)
4. Verifica ausencias justificadas (vacaciones, bajas)
5. Introduce los datos en el sistema de nóminas

{: .tip }
> **Automatización**: Si usas software de nóminas, puedes exportar los datos y cargarlos directamente sin tener que introducirlos manualmente.

### 2. Archivo histórico 📁

**Objetivo**: Conservar registros para cumplir con la obligación legal de 4 años.

**Proceso:**
1. Al finalizar cada mes, genera el reporte de todos los empleados
2. Guárdalos en una carpeta organizada por año/mes
3. Ejemplo de estructura:
```
/Reportes_Mensuales/
  └── 2024/
      ├── Enero/
      │   ├── Juan_Perez_Enero2024.pdf
      │   └── Maria_Garcia_Enero2024.pdf
      └── Febrero/
          └── ...
```

{: .important }
> **Obligación legal**: Según el RD 8/2019, debes conservar los registros durante **mínimo 4 años**. Este archivo mensual te asegura el cumplimiento.

### 3. Comunicación con empleados 📧

**Objetivo**: Enviar a cada trabajador su resumen mensual de forma transparente.

**Proceso:**
1. Genera el reporte del empleado
2. Haz clic en **"Enviar por email"** y adjúntaselo directamente (el email del trabajador se rellena solo), o descárgalo y envíalo tú mismo con un mensaje tipo:

```
Asunto: Resumen de fichajes - Marzo 2024

Hola [Nombre],

Adjunto encontrarás tu informe mensual de fichajes correspondiente a marzo 2024.

Horas trabajadas: 160h 30m
Días trabajados: 20 días
Ausencias: 2 días (vacaciones)

Si detectas algún error, por favor contacta con RRHH antes del día 5.

Saludos,
Departamento de RRHH
```

### 4. Auditorías internas 🔍

**Objetivo**: Revisar el cumplimiento de un empleado durante un período extenso.

**Proceso:**
1. Genera el informe anual (selecciona "Todos" en mes)
2. Analiza tendencias: ¿Ha mejorado la puntualidad? ¿Muchas ausencias?
3. Documenta para reuniones de evaluación de desempeño
4. Conserva como evidencia objetiva en caso de conflictos laborales

---

## Diferencias entre Reporte Mensual e Informe de Inspección

{: .note }
> Son el **mismo informe**, pero con diferentes contextos de uso:

| Aspecto | Reporte Mensual | Informe Inspección |
|---------|-----------------|-------------------|
| **Uso** | Interno (nóminas, RRHH) | Externo (Inspección de Trabajo) |
| **Frecuencia** | Mensual (proactivo) | Bajo requerimiento (reactivo) |
| **Destinatario** | Empresa, empleado | Inspección de Trabajo, auditorías |
| **Observaciones** | Más flexibles | Más formales |
| **Conservación** | Recomendado | Obligatorio (4 años) |

---

## Casos especiales

### Empleado con múltiples fichajes por día

Si un empleado tiene pausas largas (por ejemplo, jornada partida):

**Ejemplo:**
- Entrada: 09:00
- Salida: 14:00 (pausa comida)
- Entrada: 16:00
- Salida: 20:00

**En el reporte aparecerá:**
- Fichajes: 4 (2 pares)
- Total horas: 9 horas (de 09:00 a 20:00)
- Horas efectivas: 9 horas (restando la pausa)

### Día compensado parcialmente (media jornada)

Si el empleado compensa parte de la jornada y ficha solo la otra mitad (por ejemplo, compensa la mañana de 4 horas y trabaja la tarde), ese día **no se descuenta la pausa de comida**, porque con tan pocas horas no llegó a hacerla:

**Ejemplo:** horario de 09:00 a 18:00 (8h efectivas, 1h de pausa configurada)
- Compensatorio aprobado: 4h (09:00 - 13:00)
- Fichajes: 14:00 - 18:10 (4h 10m)

**En el reporte aparecerá:**
- Horas teóricas: 8h
- Horas efectivas: 8h 10m (4h 10m fichadas + 4h compensadas, sin restar la pausa)
- Diferencia: +0h 10m
- Y una fila naranja propia con los -4h del día compensatorio disfrutado

{: .note }
> La regla general: la pausa del horario se descuenta solo cuando el día suma **6 horas o más** de fichajes. En días completos el cálculo es el de siempre (total menos pausa); en medias jornadas compensadas o días cortos, las horas fichadas cuentan íntegras.

### Empleado con jornada intensiva en verano

Si el empleado cambia a jornada intensiva (solo mañanas) en verano:

1. Asegúrate de que su horario asignado refleje el cambio temporal
2. El reporte mostrará las horas según el nuevo horario
3. En observaciones, añade: "Jornada intensiva de verano: junio-agosto"

### Empleado con horas extras

Si un empleado trabaja más horas de las teóricas:

- El reporte mostrará la diferencia como **positiva**
- Ejemplo: "Diferencia: +8h 00m"
- En observaciones, indica si las horas extras fueron autorizadas

### Empleado de baja todo el mes

Si un empleado estuvo de baja médica todo el mes:

- Días trabajados: 0
- Total horas: 0h 00m
- En cada día aparecerá: "Baja médica", con las horas teóricas de su horario y la diferencia en negativo (misma regla que la bolsa de horas extras)
- El reporte sigue siendo válido y debe conservarse

### Vacaciones y ausencias: ¿cuentan como jornada cumplida?

| Tipo de ausencia | Horas Teóricas | Horas Efectivas | Diferencia Real |
|------------------|----------------|-----------------|-----------------|
| **Vacaciones** | No cuentan (día neutro, fila con "-") | No cuentan | Neutra (no mueve el saldo) |
| **Tipo con "Computa como tiempo efectivo" activado** (formación, permisos retribuidos) | Cuenta la jornada como cumplida | Suma la duración registrada de la ausencia más los fichajes | Real: lo no cubierto resta y el exceso suma, igual que la bolsa |
| **Tipo sin "Computa como tiempo efectivo"** (bajas, permisos sin sueldo, asuntos propios) | Cuenta la jornada del horario | Solo los fichajes reales del día | Negativa si no se cubre el horario; si el empleado trabaja parte del día, muestra su diferencia real |

{: .tip }
> **Criterio habitual en España**: para el registro de jornada, las vacaciones y los permisos retribuidos se consideran tiempo de trabajo efectivo, así que normalmente deben llevar la casilla **"Computa como tiempo efectivo"** activada. Las bajas médicas no la llevan.

Las **vacaciones** no penalizan la diferencia total del informe: un mes de vacaciones no aparece como si el trabajador debiera esas horas. Las **bajas y permisos sin sueldo** restan igual que en la bolsa de horas extras: el horario no cubierto se refleja como diferencia negativa del período.

### Días trabajados sin horario

Si un empleado ficha un día sin horario asignado (por ejemplo, un sábado sin turno):

- La fila aparece **resaltada en rojo**
- Horas Teóricas: **0m** (no tenía jornada asignada)
- La Diferencia Real muestra las horas trabajadas completas (con signo positivo)
- El encabezado añade el aviso "Días trabajados sin horario"

Esas horas cuentan como trabajadas en los totales.

### Fichaje incompleto (entrada sin salida)

Si un día tiene un número impar de fichajes (una entrada sin salida registrada):

- La marca sin pareja **no computa** como tiempo trabajado
- La fila muestra el aviso **"Salida sin registrar"** en rojo bajo las horas trabajadas
- La diferencia de ese día puede aparecer como déficit hasta que se corrija el fichaje

{: .important }
> Corrige el fichaje desde la **Gestión de Fichajes** y vuelve a generar el informe para que los totales reflejen la jornada real.

---

## Automatizar la generación mensual

### Proceso recomendado

Para empresas con muchos empleados, puedes automatizar parte del proceso:

1. **Día 1-3 del mes siguiente**:
   - Genera el reporte de todos los empleados
   - Usa la opción de exportación masiva si está disponible

2. **Día 4-5**:
   - Revisa los reportes
   - Detecta ausencias injustificadas o fichajes incompletos
   - Contacta con empleados para corregir antes de nóminas

3. **Día 6-8**:
   - Vuelve a generar los reportes (versión final)
   - Archiva en carpetas organizadas
   - Envía a cada empleado su PDF con el botón **"Enviar por email"**

{: .tip }
> **Consejo**: Crea una plantilla de email para enviar a los empleados cada mes. Solo tendrás que cambiar el mes y adjuntar el PDF correspondiente.

---

## Preguntas frecuentes

### ¿Puedo generar reportes de años anteriores?

Sí, AhoraFicho conserva todo el histórico. Puedes generar reportes de cualquier mes desde que empezaste a usar la plataforma (dentro de los últimos 5 años en el desplegable).

### ¿Qué hago si detecto un error en un reporte ya generado?

1. Corrige el error en el sistema (edita el fichaje incorrecto)
2. Vuelve a generar el reporte
3. El nuevo PDF reflejará los datos correctos
4. **No modifiques manualmente** el PDF, pierde validez

### ¿Los empleados pueden descargar su propio reporte?

Depende de la configuración. Si lo permites, los empleados con rol "Empleado" pueden acceder a su historial y descargar sus propios reportes desde su perfil.

### ¿El reporte incluye datos de otros empleados?

No, cada reporte es **individual**. Solo contiene datos del empleado seleccionado.

### ¿Puedo generar un reporte de varios empleados a la vez?

Actualmente no en un solo PDF. Debes generar un PDF por cada empleado. Sin embargo, puedes usar el [Resumen Semanal](/reportes/resumen-semanal-departamento/) o [Diario](/reportes/resumen-diario-departamento/) para ver múltiples empleados en un solo reporte.

### ¿A qué email llega el informe con "Enviar por email"?

Se rellena automáticamente el email del trabajador seleccionado, pero puedes cambiarlo por cualquier otra dirección en la ventana de envío antes de mandarlo. El informe viaja como **adjunto**, en el formato seleccionado en el formulario (PDF o Excel).

---

## Consejos para gestionar reportes mensuales

✅ **Establece una rutina**: Genera los reportes siempre los primeros días del mes

✅ **Organiza bien los archivos**: Usa una estructura de carpetas clara (año/mes)

✅ **Haz backups**: Guarda copias en la nube (Drive, OneDrive, Dropbox)

✅ **Revisa antes de nóminas**: Verifica que no haya errores antes de procesar pagos

✅ **Comunica con transparencia**: Envía a los empleados su resumen para evitar malentendidos

✅ **Conserva 4 años**: Cumple con la obligación legal de conservación

---

## ¿Necesitas ayuda?

Si tienes dudas sobre cómo generar o gestionar reportes mensuales:

- 📧 Email: soporte@ahoraficho.es
- 💬 [Preguntas Frecuentes](/preguntas-frecuentes/)

---

## Guías relacionadas

- 👉 [Informe para Inspección de Trabajo](/reportes/informe-inspeccion-trabajo/)
- 👉 [Resumen Diario por Departamento](/reportes/resumen-diario-departamento/)
- 👉 [Consultar Mis Fichajes (Empleado)](/guias-por-rol/empleado/consultar-mis-fichajes/)
- 👉 [Asignar Vacaciones](/guias-por-rol/administrador/asignar-vacaciones/)