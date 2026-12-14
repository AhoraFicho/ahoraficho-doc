---
layout: default
title: Entregas de Material
parent: Administrador
grand_parent: Guías por Rol
nav_order: 13
---

# Entregas de Material
{: .no_toc }

Cómo registrar el material entregado a los trabajadores, gestionar firmas, renovaciones y generar los informes para inspección.
{: .fs-6 .fw-300 }

{: .note }
> Este módulo está disponible si tu empresa tiene **Entregas de material** activado. El registro de entregas de EPIs firmado es exigible en Inspección de Trabajo (RD 773/1997).

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Dónde está cada cosa

| Pantalla | Menú | Para qué |
|:---------|:-----|:---------|
| **Entregas** | Equipo → Entregas | Registrar entregas, gestionar firmas, renovaciones, devoluciones e informes |
| **Material** (catálogo) | Configuraciones → Tipos y catálogos → Material | Crear y mantener el catálogo de materiales |
| **Mis entregas** (trabajador) | Mi Trabajo → Mis entregas | Donde el trabajador firma sus entregas |

---

## Crear el catálogo de material

Antes de registrar entregas, da de alta los materiales en **"Configuraciones" → "Tipos y catálogos" → "Material"** → **"Crear nuevo"**:

| Campo | Descripción |
|:------|:------------|
| **Nombre** | Nombre del material (ej: "Casco blanco") |
| **Categoría** | EPI, Uniformidad, Herramienta, Electrónica, Llaves y accesos u Otro |
| **Descripción** | Detalle opcional del material |
| **Periodicidad de renovación** | Cada cuánto hay que renovar el material. Atajos: **6m, 1a, 2a, 3a** o un valor personalizado en días. Déjalo vacío si no requiere reposición (ej: una llave) |
| **Activo** | Los materiales inactivos no se pueden seleccionar en nuevas entregas |

{: .warning }
> Un material **con entregas registradas no se puede eliminar**. Desactívalo para dejar de usarlo: así el histórico de entregas conserva siempre la referencia al material.

---

## Registrar una entrega

Ve a **"Equipo" → "Entregas"** y pulsa **"Nueva entrega"**:

1. Selecciona el **trabajador** destinatario
2. Indica la **fecha de entrega** (por defecto, hoy)
3. Añade las **líneas de material**: por cada línea elige material, cantidad, talla o referencia y observaciones opcionales
4. Añade todas las líneas que necesites: todo el kit queda agrupado bajo **una única firma**
5. Escribe observaciones generales si aplica y pulsa **"Registrar entrega"**

La entrega queda **pendiente de firma** y el trabajador recibe un **aviso por email y en la app** con acceso directo a Mis entregas para firmar.

### Las tres formas de cerrar la firma

| Forma | Cuándo usarla |
|:------|:--------------|
| **Firma del trabajador** (por defecto) | El trabajador firma desde su app con su firma en pantalla |
| **Firmado en papel** | El trabajador firmó físicamente: pulsa el icono de firma en papel, indica el nombre de quien firmó y la entrega queda registrada sin firma electrónica |
| **Recordatorio** | La entrega sigue pendiente: pulsa el icono de enviar para reenviar el aviso al trabajador |

---

## Gestionar entregas desde el listado

El listado muestra los contadores superiores (**pendientes de firma, próximas a renovar y entregas del año**), los filtros (trabajador, material, estado y **solo próximas a vencer**) y una tabla con:

- **Resumen del kit** (ej: "Casco × 1, Guantes × 2")
- **Estado** con badge de color
- **Próxima renovación** con **semáforo**: verde (lejos), ámbar (dentro de la ventana de aviso) y rojo (vencida)

Las acciones por fila (según el estado de la entrega):

- 🔍 **Ver detalle**: ficha completa con líneas, firma embebida y descarga del PDF
- ✉️ **Reenviar aviso de firma** (solo pendientes)
- ✍️ **Firmado en papel** (solo pendientes)
- 🔄 **Renovar entrega** (solo firmadas): abre el formulario precargado con el mismo trabajador y las líneas de la entrega; al guardar queda enlazada con la entrega anterior
- 📦 **Registrar devolución** (solo firmadas sin devolución): fecha y observaciones; el estado pasa a **Devuelta**
- ⛔ **Anular entrega**: pide un **motivo obligatorio**; la entrega queda **Anulada** conservando el registro con fecha y usuario

{: .important }
> Las entregas firmadas **nunca se eliminan**: solo se anulan o devuelven. Así el expediente de entrega de EPIs está completo ante una inspección.

---

## Vista desde la ficha del trabajador

Pulsa el **nombre del trabajador** en cualquier fila: el listado se filtra a sus entregas y aparece una **barra con el botón del anexo de inspección**. Es la vista del expediente completo de ese trabajador.

---

## Informes y exportación

### Justificante en PDF (por entrega)

Desde el detalle de la entrega o desde Mis entregas del trabajador: incluye los datos, las líneas del kit, la firma embebida del trabajador o la referencia de firma en papel.

### Anexo de inspección (por trabajador)

Con el listado filtrado por trabajador (o desde el detalle de una entrega), pulsa **"Anexo de inspección"**: genera un PDF con el **histórico completo de entregas** del trabajador, cada una con su material y su firma. Es el documento que se presenta ante Inspección de Trabajo.

### Export Excel

El botón **"Exportar Excel"** descarga el listado con los **filtros aplicados** en ese momento: fecha, trabajador, material, estado, firma y próxima renovación.

---

## Renovaciones automáticas

Cada línea de una entrega tiene fecha de renovación calculada con la periodicidad de su material (fecha de entrega + periodicidad). Cuando la fecha entra en la **ventana de aviso** configurada, el sistema notifica por email y app:

- Al **trabajador**, para que tenga constancia de que el material toca renovarse
- Al **administrador** que registró la entrega, para que gestione la renovación

Las notificaciones se envían **una única vez** por entrega y fecha, aunque el aviso diario se ejecute varias veces.

---

## Preguntas frecuentes

### El trabajador no firma la entrega

Usa el icono de **reenviar aviso**. Si la entrega se firmó físicamente en papel, regístrala directamente como **Firmada en papel**.

### Me equivoqué al registrar una entrega

Anúlala con su motivo: queda registrada como **Anulada** y puedes crear la entrega correcta después. Las entregas ya firmadas no se borran.

### ¿Puedo entregar el mismo material dos veces el mismo día?

Sí: son entregas distintas, cada una con su firma. El sistema solo impide repetir el mismo material **dentro del mismo kit**.

---

## Guías relacionadas

- 👉 [Módulo de Entregas de material](/modulos/entregas/)
- 👉 [Mis Entregas (guía del empleado)](/guias-por-rol/empleado/mis-entregas/)
- 👉 [Informe para Inspección de Trabajo](/reportes/informe-inspeccion-trabajo/)
