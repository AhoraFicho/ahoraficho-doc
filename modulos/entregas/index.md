---
layout: default
title: Entregas de material
nav_order: 14
has_children: false
permalink: /modulos/entregas/
---

# Módulo de Entregas de material
{: .no_toc }

Registra el material entregado a cada trabajador (EPIs, uniformes, herramientas, dispositivos...) con firma de recogida y avisos de renovación.
{: .fs-6 .fw-300 }

{: .note }
> **Módulo opcional**: Solo disponible si tu empresa tiene el módulo de **Entregas de material** activado.

{: .important }
> El registro de entregas de EPIs firmado por el trabajador es exigible en una **Inspección de Trabajo** (RD 773/1997, art. 4.2). Este módulo genera ese registro completo, con firma incluida, listo para entregar en PDF.

---

## ¿Qué es una entrega?

Una **entrega** agrupa todo el material que recibe un trabajador en un momento dado (un **kit**): por ejemplo, un casco, dos pares de guantes y una llave de taquilla en la misma fecha. Todo el kit queda asociado a **una única firma** del trabajador.

Cada entrega puede estar en uno de estos estados:

| Estado | Significado |
|:-------|:------------|
| **Pendiente de firma** | Registrada por el administrador; espera a que el trabajador firme desde su app |
| **Firmada** | El trabajador firmó con su firma en pantalla desde **Mis entregas** |
| **Firmada en papel** | El administrador registró una entrega firmada físicamente en papel (sin firma electrónica) |
| **Devuelta** | El material fue devuelto (con fecha y observaciones) |
| **Anulada** | La entrega se canceló con motivo; el registro se conserva para trazabilidad |

{: .important }
> Las entregas firmadas **nunca se eliminan**: solo se anulan o devuelven. Así el histórico completo siempre está disponible para inspección.

---

## Para el empleado: "Mis entregas"

Ve a **"Mi Trabajo" → "Mis entregas"**. Si tienes entregas pendientes, verás un aviso con el número de pendientes y un **badge** en el menú.

### Firmar una entrega

1. En la tarjeta de la entrega pendiente, pulsa **"Firmar"**
2. Dibuja tu firma con el dedo o el ratón dentro del recuadro (puedes borrarla y repetirla cuantas veces quieras)
3. Pulsa **"Confirmar firma"**

La entrega pasa a estado **Firmada** y quien la registró recibe un aviso de que ya está firmada.

### Descargar el justificante

Cada tarjeta tiene el botón de **descarga del justificante en PDF** con los datos de la entrega, las líneas de material y tu firma embebida.

---

## Para el Administrador: "Entregas"

Menú **"Equipo" → "Entregas"**:

- **Contadores superiores**: entregas pendientes de firma, próximas a renovar y entregas del año
- **Filtros**: trabajador, material, estado y **solo próximas a vencer**
- **Tabla de entregas** con resumen del kit, estado y próxima renovación con **semáforo** (verde / ámbar / rojo si ya está vencida)
- **Acciones por entrega**: ver detalle, reenviar aviso de firma, registrar firma en papel, renovar, registrar devolución y anular
- Al pulsar el **nombre del trabajador** se filtra el listado a sus entregas (la vista de su ficha) con el botón del **anexo de inspección**

### Registrar una nueva entrega

1. Pulsa **"Nueva entrega"**
2. Selecciona el **trabajador** y la **fecha de entrega**
3. Añade las **líneas de material**: material del catálogo, cantidad, talla/referencia y observaciones (todas las que necesites)
4. Pulsa **"Registrar entrega"**

El trabajador recibe un **aviso por email y en la app** para firmar desde Mis entregas. Puedes reenviar el aviso cuando quieras con el botón de recordatorio.

{: .note }
> **Firma en papel**: si el trabajador firmó físicamente, usa el botón de **"Firmado en papel"** e indica el nombre de quien firmó. La entrega queda registrada sin firma electrónica y el justificante lo refleja.

### Registrar la firma en papel, devolver o anular

- **Firmado en papel**: registra una entrega que se firmó físicamente (pide el nombre de quien firmó)
- **Registrar devolución**: cierra el ciclo del material con fecha y observaciones (por ejemplo, en la baja de un trabajador); la entrega pasa a **Devuelta**
- **Anular entrega**: cancela la entrega con motivo obligatorio; queda en **Anulada** conservando el registro

{: .warning }
> La anulación no borra la entrega: queda marcada con el motivo, la fecha y quién la anuló, para que el histórico sea completo.

### Renovar material

Cada material del catálogo tiene una **periodicidad de renovación** (por ejemplo, casco cada 3 años, guantes cada 6 meses). Al alcanzar la fecha, el semáforo del listado avanza y el sistema avisa por email y app al trabajador y al administrador dentro de la ventana configurada.

El botón **"Renovar"** abre el formulario de nueva entrega ya precargado con el mismo trabajador y las líneas de la entrega anterior; al guardar, la entrega nueva queda **enlazada** con la que renueva.

---

## El catálogo de material

Menú **"Configuraciones" → "Tipos y catálogos" → "Material"** (Administradores y SuperAdmin):

- **Nombre, categoría** (EPI, uniformidad, herramienta, electrónica, llaves y accesos, otro), **descripción** y **periodicidad de renovación**
- Atajos de periodicidad: **6 meses, 1 año, 2 años, 3 años** o personalizada (vacía = no requiere reposición)
- Un material con entregas registradas **no se puede eliminar**: desactívalo para dejar de usarlo y conservar el histórico

---

## Informes y exportación

| Informe | Qué incluye |
|:--------|:------------|
| **Justificante PDF** (por entrega) | Datos de la entrega, líneas del kit, firma embebida o referencia de firma en papel |
| **Anexo de inspección PDF** (por trabajador) | Histórico completo de entregas del trabajador con sus firmas, listo para entregar a Inspección de Trabajo |
| **Export Excel** | Listado filtrado de entregas con trabajador, material, estado, firma y próxima renovación |

---

## Preguntas frecuentes

### No veo el botón de firmar

Solo el propio trabajador puede firmar sus entregas pendientes. Si la entrega está firmada, en papel o anulada, ya no admite firma.

### Me equiviqué al dibujar la firma

Pulsa **"Borrar firma"** dentro del recuadro y vuelve a dibujarla antes de confirmar. Una vez confirmada, la firma queda asociada a la entrega y no se puede modificar.

### ¿La entrega firmada vale para una inspección?

Sí: el anexo de inspección por trabajador reúne todas sus entregas con fecha, material y firma de cada una en un único PDF.

---

## ¿Necesitas ayuda?

- 📧 Email: soporte@ahoraficho.es
- 💬 [Preguntas Frecuentes](/preguntas-frecuentes/)

---

## Guías relacionadas

- 👉 [Mis entregas (guía del empleado)](/guias-por-rol/empleado/mis-entregas/)
- 👉 [Entregas de material (guía del administrador)](/guias-por-rol/administrador/entregas-de-material/)
- 👉 [Módulo de Fichajes](/modulos/fichajes/)
