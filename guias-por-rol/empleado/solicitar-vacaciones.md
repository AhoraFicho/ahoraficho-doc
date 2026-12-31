---
layout: default
title: Solicitar Vacaciones
parent: Empleado
grand_parent: Guías por Rol
nav_order: 3
---

# Solicitar Vacaciones
{: .no_toc }

Cómo solicitar vacaciones, permisos y ausencias en AhoraFicho.
{: .fs-6 .fw-300 }

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Antes de empezar

### ¿Cuántos días de vacaciones tengo?

1. Ve a **"Mi Trabajo"** → **"Mis ausencias"**
2. En la parte superior verás las tarjetas de resumen por **año administrativo** (año anterior, actual y siguiente), cada una con:
   - **Aceptada**: días ya aprobados
   - **Pendiente**: días esperando aprobación
   - **Rechazada**: días denegados
   - **No usadas**: días disponibles que aún puedes solicitar

{: .important }
> **Caducidad**: Tus días pueden tener fecha de caducidad. Si tienes días próximos a caducar verás el aviso *"¡Atención! Tienes ausencias próximas a caducar"*, junto con los **días perdidos** y **días disponibles** reales.

---

## Tipos de ausencias

En el desplegable del formulario verás los tipos configurados por tu empresa. Los habituales:

| Tipo | Descripción | Descuenta vacaciones |
|:-----|:------------|:---------------------|
| **Vacaciones** | Días de descanso anuales | ✅ Sí |
| **Baja** | Incapacidad temporal | ❌ No (con adjunto) |
| **Teletrabajo** | Jornada en remoto | ❌ No |
| **Asuntos propios** | Permisos puntuales | ❌ No (con duración) |
| **Otras ausencias justificadas** | Según configuración | ❌ No |
| **Compensatorio** | Día compensatorio del banco de horas extras (si está activo) | ❌ No (consume horas del banco) |

👉 [Ver todos los tipos en detalle](/modulos/vacaciones/tipos-ausencias/)

---

## Cómo solicitar vacaciones

### Paso 1: Acceder a "Mis ausencias"

1. Ve al menú lateral **"Mi Trabajo"**
2. Selecciona **"Mis ausencias"**
3. Verás tu calendario personal de ausencias

### Paso 2: Seleccionar las fechas en el calendario

**Selecciona el rango de días arrastrando sobre el calendario** (del primer al último día): se abrirá automáticamente el formulario **"Nueva petición"** con esas fechas.

---

## Formulario de solicitud

### 🏷️ Tipo ausencia

Selecciona el tipo del desplegable. Según el tipo:

- **Vacaciones**: no se pide adjunto ni duración (descuenta del saldo)
- **Baja**: aparecen el campo de **fichero** para adjuntar el parte médico y la **duración** (opcional)
- **Resto de tipos**: aparecen el fichero (opcional) y la **duración**

### 📅 Fechas

Del primer día al último. Según cómo configure tu empresa el cómputo (**días hábiles** o **naturales**), el sistema decide qué días del rango son vacaciones:

- Los días **sin horario** (fines de semana libres, días no laborables de tu calendario) y los **festivos** **no descuentan saldo**.
- Si tu empresa computa por días hábiles, esos días excluidos se registran automáticamente en el calendario como ausencia **"No disponible"**: sirve para dejar constancia visual de que ese día no está disponible, y no consume vacaciones. Aparecerá en tu calendario y en el de tu responsable junto a los días de vacaciones.
- Si computa por días naturales, sí se cuentan todos los días del rango (salvo festivos, que se marcan también como "No disponible").

### 🗓️ Año administrativo

Selecciona a qué año se imputa la ausencia (año anterior, actual o siguiente), según el saldo que quieras consumir. Si los días del año anterior ya han caducado, esa opción aparecerá deshabilitada y verás el aviso correspondiente.

### 🌗 Jornada (media jornada)

Para una **ausencia de un solo día**, si el tipo y tu horario lo permiten, puedes elegir:

- **Jornada completa** (todo el día, 1 día de saldo)
- **Mañana** (medio día de saldo)
- **Tarde** (medio día de saldo)

{: .note }
> Tu horario debe tener un corte de media jornada y horas previstas en la franja. Las solicitudes pendientes y aprobadas ocupan su franja. Una jornada completa ocupa ambas.

Por ejemplo, solicita **Vacaciones → Mañana**. Vuelve a seleccionar la misma fecha y solicita **Asuntos propios → Tarde**. Cada solicitud tiene su propio estado, motivo y justificante cuando corresponda. Se reserva medio día de cada bolsa. Si te rechazan la tarde, puedes volver a solicitarla sin cambiar la mañana.

### ⏱️ Duración (para permisos)

En media jornada, la duración se calcula automáticamente según los bloques de tu horario. En los permisos de jornada completa que admiten duración puedes indicarla o modificarla más tarde desde el listado.

Según cómo tenga configurada la plataforma tu empresa, el campo de duración se muestra de dos formas:

- **Desplegable con opciones fijas**: de 30 minutos a 10 horas, en intervalos de 30 minutos.
- **Campo numérico libre**: introduces directamente los minutos que necesitas.

{: .note }
> Si en tu empresa ves el campo numérico en lugar del desplegable, escribe la duración del permiso en minutos (por ejemplo, `45` para tres cuartos de hora).

### 📎 Fichero (opcional, obligatorio en baja)

Adjunta documentación de apoyo (parte médico, justificante...). Formatos admitidos: PDF, imágenes y documentos de oficina.

### 💬 Motivo

Campo de texto libre para dar contexto al aprobador:

- ✅ "Vacaciones de verano planificadas con antelación"
- ✅ "Asunto personal - cita médica especialista"

### Guardar

Pulsa **"Guardar"**. Verás *"Datos guardados correctamente"* y la solicitud quedará **pendiente** en el calendario (en amarillo).

Mensajes de validación habituales:

- *"No tienes suficientes días de vacaciones disponibles para solicitar X día(s). Disponible actual: Y día(s)."*
- *"No puedes solicitar vacaciones en el rango seleccionado porque hay fechas bloqueadas para el edificio..."* (si tu empresa usa bloqueos de vacaciones)
- *"No hay días válidos nuevos para solicitar en el rango seleccionado."* (si ya tienes solicitudes sobre esos días)

---

## Proceso de aprobación

### ¿Quién aprueba mi solicitud?

1. **Tu Responsable** (Manager 1 de tu ficha; si no tienes, se pasa al segundo responsable o al Administrador)
2. Si tu empresa tiene activada la **doble aprobación** y tienes **Responsable 2**: tras aprobar tu responsable, la solicitud pasa a **"Pendiente Segunda Aprobación"** y la resuelve tu segundo responsable
3. Los **Administradores** pueden resolver cualquier solicitud de la empresa

### Estados de una solicitud

| Estado | Color | Descripción |
|:-------|:------|:------------|
| **Pendiente** | 🟡 Amarillo | Esperando primera aprobación |
| **Pendiente Segunda Aprobación** | 🟠 Naranja | Aprobada por tu primer responsable; falta el segundo (solo con doble aprobación activada) |
| **Aceptada** | 🟢 Verde | Aprobada: puedes disfrutarla |
| **Rechazada** | 🔴 Rojo | Denegada |

### Notificaciones

Recibirás un **email** y una **notificación push** cuando tu solicitud cambie de estado o tenga comentarios del aprobador.

---

## Ver el estado de tus ausencias

### Calendario

En **"Mis ausencias"** el calendario muestra tus ausencias con colores por estado (verde aceptadas, amarillo pendientes, rojo rechazadas, naranja segunda aprobación).

### Listado de ausencias

Debajo del calendario tienes el listado detallado con: fecha, **año administrativo**, tipo (con badge Mañana/Tarde en media jornada), duración, estado, motivo y **usuario aprobador**.

---

## Modificar o cancelar una solicitud

### Eliminar una solicitud futura

Puedes eliminar cualquier ausencia con **fecha futura** (pendiente o aceptada):

1. Ve a **"Mis ausencias"**
2. Localiza el día en el listado
3. Pulsa el icono de **papelera** 🗑️
4. Confirma la eliminación

### Otras acciones sobre tus ausencias

- **Subir adjunto** 📤: si el tipo lo permite y aún no tiene archivo
- **Modificar duración** ✏️: en cualquier tipo salvo vacaciones (con desplegable de 30 minutos a 10 horas o campo libre de minutos, según la configuración de tu empresa); también puedes añadirla si la ausencia se creó sin duración

{: .warning }
> **No se pueden editar las fechas ni el tipo** de una solicitud: si te has equivocado, elimínala y crea una nueva. Para cancelar una ausencia que ya ha empezado o pasada, contacta con tu Manager o Administrador.

---

## Calendario del equipo

Puedes consultar las ausencias de tus compañeros:

1. Ve a **"Equipo"** → **"Calendario del equipo"**
2. Verás un calendario con las ausencias **aprobadas** del equipo
3. Útil para planificar tus vacaciones evitando coincidencias

---

## Casos especiales

### Vacaciones de medio día

Si solo necesitas la mañana o la tarde de un día concreto: selecciona ese único día en el calendario y elige **"Mañana"** o **"Tarde"** en el campo Jornada (si tu horario lo permite). Solo descuenta medio día.

### Ausencia urgente o de última hora

1. Créala normalmente
2. En **Motivo** indica: "Urgente - [motivo]"
3. Contacta por otro medio con tu Manager (email, teléfono)
4. Explica la situación

{: .warning }
> Las ausencias de última hora pueden ser rechazadas si no hay cobertura o justificación adecuada.

### Baja médica

1. Selecciona tipo **"Baja"**
2. **Adjunta el parte médico**
3. Indica las fechas (primera fecha de baja y alta estimada)

Puedes **subir partes de confirmación** posteriores desde el listado con el icono de subida 📤.

### Día compensatorio (banco de horas extras)

Si tu empresa tiene el **banco de horas extras** activo, los días compensatorios se piden desde este mismo formulario (**"Mi Trabajo" → "Mis ausencias"**) eligiendo el tipo **Compensatorio**: déjalo sin duración para un día completo o indica los minutos para unas horas. Sigue el flujo normal de aprobación y, al aprobarse, las horas se descuentan de tu bolsa.

👉 [Ver guía: Banco de horas extras](/modulos/banco-horas/)

---

## Preguntas frecuentes

### ¿Puedo solicitar vacaciones aunque no tenga días disponibles?

No: el sistema validará tu saldo y te avisará si no tienes días suficientes. Consulta con tu Manager si puedes adelantar días del año siguiente (el año administrativo lo permite si tu empresa lo configura).

### ¿Qué pasa si mi responsable no aprueba a tiempo?

La solicitud permanece **Pendiente** (o **Pendiente Segunda Aprobación**) hasta que se valide. Recuerda amablemente a tu responsable o contacta con un Administrador si urge.

### ¿Los festivos cuentan como vacaciones?

No: los festivos configurados no se descuentan del saldo. Si tu empresa computa por días hábiles, los festivos dentro del rango solicitado aparecen en el calendario como **"No disponible"**, sin consumir vacaciones.

### ¿Qué pasa si me pongo enfermo durante mis vacaciones?

Según el Estatuto de los Trabajadores las vacaciones se interrumpen. Comunícalo a tu empresa: el Administrador gestionará la situación (la app no lo hace automáticamente).

### ¿Puedo solicitar vacaciones para el año que viene?

Sí, mediante el **año administrativo** del formulario (si tu empresa lo permite y tienes saldo asignado de ese año).

### ¿Por qué aparece "bloqueado" un rango de fechas?

Tu empresa puede tener **bloqueos de vacaciones** configurados para ciertos edificios y fechas (por ejemplo, campaña de Navidad). En ese periodo no se pueden solicitar vacaciones.

---

## Buenas prácticas

### ✅ Haz

- Solicita vacaciones con la mayor antelación posible
- Verifica el calendario del equipo antes de solicitar
- Comunica tus planes a tu Manager informalmente antes de solicitar
- Adjunta documentación cuando sea necesario

### ❌ Evita

- Solicitar vacaciones de última hora sin motivo justificado
- Coincidir con muchos compañeros de tu equipo
- Dejar días sin usar hasta que caduquen: recibirás avisos, ¡úsalo a tiempo!

---

## ¿Necesitas ayuda?

- 👨‍💼 Contacta con tu Manager
- 🔧 Habla con tu Administrador
- 📧 Email: soporte@ahoraficho.es

---

## Guías relacionadas

- 👉 [Aprobar Vacaciones (Manager)](/guias-por-rol/manager/aprobar-vacaciones/)
- 👉 [Tipos de ausencias](/modulos/vacaciones/tipos-ausencias/)
- 👉 [Banco de horas extras](/modulos/banco-horas/)
- 👉 [Mi perfil](/guias-por-rol/empleado/mi-perfil/)
