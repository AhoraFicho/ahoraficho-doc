---
layout: default
title: Documentos
nav_order: 12
has_children: true
permalink: /modulos/documentos/
---

# Módulo de Documentos
{: .no_toc }

Gestiona documentos de empleados: contratos, nóminas, certificados y cualquier archivo importante relacionado con RRHH.
{: .fs-6 .fw-300 }

{: .note }
> **Módulo opcional**: Solo disponible si tu empresa tiene el módulo de **Documentos** activado.

---

## ¿Qué es el módulo de Documentos?

Sistema de gestión documental integrado para almacenar y organizar archivos de empleados de forma segura y accesible.

### Funcionalidades

- 📁 **Carpetas**: Organiza por tipo de documento
- ⬆️ **Subir archivos**: PDF, Word, Excel, imágenes
- 📤 **Subida masiva**: varios PDF a la vez con asociación automática por DNI
- 🔒 **Privacidad**: Solo empleado y administradores ven sus docs
- 📧 **Notificaciones**: Alertas cuando se sube un documento
- ⬇️ **Descargas**: Empleados descargan sus propios docs

---

## Tipos de documentos típicos

### Para empleados
- **Contratos**: Laboral, prácticas, temporal
- **Nóminas**: Mensuales
- **Certificados**: Empresa, antigüedad, retenciones
- **Formación**: Certificados de cursos
- **Médicos**: Reconocimientos médicos
- **Otros**: Cualquier documento relevante

### Para empresa
- **Documentación legal**: Seguros, licencias
- **Políticas**: Manual del empleado, código ético
- **Procedimientos**: Protocolos internos

---

## Subir documentos (Administrador)

1. Ve a **"Empresa"** → **"Gestión de documentos"**
2. Selecciona el empleado y haz clic en **"Subir documento"**
3. Completa:
   - **Tipo**: Contrato, Nómina, Certificado, etc.
   - **Nombre**: Descripción del archivo
   - **Archivo**: Selecciona PDF/Word/Imagen
   - **Requiere acuse de recibo**: el empleado deberá confirmar que lo ha recibido
4. Sube el documento (el empleado recibirá una notificación)

También puedes subir documentos desde la ficha del trabajador (**"Configuraciones" → "Trabajadores"** → Editar → Documentos).

---

## Subida masiva con asociación por DNI (Administrador)

Para repartir de una sola vez muchos documentos de personas distintas (típicamente las nóminas del mes), usa el botón **"Subida masiva de documentos"** en la pantalla de gestión de documentos.

### Paso 1: Subir los PDF

1. Ve a **"Empresa" → "Gestión de documentos"** y pulsa **"Subida masiva de documentos"**.
2. Completa el formulario:
   - **Título**: nombre base que se aplicará a todos los documentos generados (p. ej. "Nóminas Enero 2026").
   - **Categoría**: carpeta donde se clasificarán.
   - **Archivo**: selecciona **uno o varios PDF** a la vez.
   - **Requiere acuse de recibo**: si se marca, cada empleado deberá confirmar la lectura antes de descargar.
3. Pulsa **"Continuar"**.

{: .note }
> Solo se admiten ficheros PDF. Si alguno de los ficheros seleccionados no es un PDF válido, se rechaza con un aviso indicando cuáles, y el resto continúa con normalidad.

### Paso 2: Revisar las asignaciones

En la pantalla de asignación verás una miniatura por cada documento detectado:

- El sistema lee cada página de cada PDF y la **asocia automáticamente al trabajador cuyo DNI o NIE aparece en el documento**. Cada documento llega preasignado con la marca **"Detectado por DNI"**.
- Las páginas consecutivas del mismo trabajador dentro de un mismo PDF se agrupan en un **único documento** (p. ej. una nómina de dos páginas).
- Si una página no contiene ningún DNI o el DNI no corresponde a ningún trabajador de la empresa, el documento queda **"Sin asignar"**: puedes asignarlo a mano con el botón de asignar o dejarlo sin enviar.
- Si el mismo DNI aparece asociado a varios trabajadores, el documento se marca con un aviso de **"DNI duplicado"** y debes elegir el destinatario manualmente.

Al confirmar el envío se muestra un resumen con el número de documentos creados y los omitidos. Los documentos sin asignar **no se envían a nadie**.

{: .important }
> La detección automática necesita que el **DNI esté guardado en la ficha del trabajador**. Si un PDF es un escaneo sin texto legible y tu instalación tiene activada la opción de **IA para subida masiva**, AhoraFichoIA leerá la página para intentar identificar el DNI: esos documentos llegarán marcados como **"Detectado por IA"** y conviene revisarlos antes de enviar. Si una página no se detecta, siempre podrás asignarla manualmente en el paso 2.

---

## Consultar mis documentos (Empleado)

1. Ve a **"Mi Trabajo"** → **"Mis documentos"**
2. Verás todos tus archivos organizados por tipo
3. Haz clic en cualquier documento para descargarlo
4. Si requiere **acuse de recibo**, confirma su recepción

**Documentos comunes que encontrarás:**
- Tu contrato laboral
- Nóminas de los últimos meses
- Certificados emitidos
- Reconocimientos médicos

---

## Carpetas y organización

### Estructura recomendada

```
Empleado: Juan Pérez
├── Contratos/
│   ├── Contrato_indefinido_2023.pdf
│   └── Anexo_teletrabajo_2024.pdf
├── Nóminas/
│   ├── Nomina_Enero_2025.pdf
│   ├── Nomina_Febrero_2025.pdf
│   └── ...
├── Certificados/
│   ├── Certificado_empresa_2024.pdf
│   └── Certificado_retenciones_2024.pdf
├── Formación/
│   └── Curso_PRL_2024.pdf
└── Otros/
    └── Reconocimiento_medico_2024.pdf
```

---

## Seguridad y privacidad

### ¿Quién puede ver mis documentos?

- ✅ **Tú**: Todos tus documentos
- ✅ **Administradores**: Documentos de todos
- ❌ **Otros empleados**: NO pueden ver tus documentos
- ❌ **Managers**: Solo si les das permiso explícito

### Cumplimiento LOPD

- Datos cifrados en tránsito y reposo
- Acceso controlado por roles
- Trazabilidad de descargas
- Eliminación segura al finalizar contrato (+4 años)

---

## Notificaciones

### Cuando se sube un documento

El empleado recibe email:
```
Asunto: Nuevo documento disponible - Nómina Febrero 2025

Hola Juan,

Se ha subido un nuevo documento a tu perfil:
- Tipo: Nómina
- Nombre: Nómina Febrero 2025

Accede a AhoraFicho para descargarlo.
```

### Recordatorios

El sistema puede enviar recordatorios:
- Documentos pendientes de firma
- Renovaciones próximas (contratos temporales)
- Reconocimientos médicos caducados

---

## Firma digital (si está activa)

Algunos documentos pueden requerir firma electrónica:

1. Recibes notificación de documento pendiente de firma
2. Accedes al documento
3. Revisas el contenido
4. Firmas digitalmente
5. El documento queda firmado y archivado

**Documentos que suelen requerir firma:**
- Contratos laborales
- Anexos y modificaciones
- Acuse de recibo de políticas
- Acuerdos de confidencialidad

---

## Vencimientos y renovaciones

El sistema puede alertar sobre:

- 📅 Contratos temporales próximos a vencer
- 📅 Reconocimientos médicos caducados
- 📅 Certificados de formación expirados
- 📅 Documentación legal a renovar

**Alertas:**
- 30 días antes: Primera alerta
- 15 días antes: Segunda alerta
- 7 días antes: Alerta urgente

---

## Solicitar documentos

### Como empleado

Si necesitas un certificado:
1. Ve a **"Mis Documentos"** → **"Solicitar documento"**
2. Selecciona tipo:
   - Certificado de empresa
   - Certificado de retenciones
   - Vida laboral
   - Otros
3. Añade comentarios (para qué lo necesitas)
4. Envía solicitud

RRHH lo generará y lo subirá en 24-48h laborables.

---

## Archivar documentos antiguos

Los documentos no se eliminan automáticamente (obligación legal 4 años), pero se pueden archivar:

- Documentos de hace más de 2 años → Carpeta "Archivo"
- Solo visibles si buscas específicamente
- Liberan espacio visual en la vista principal

---

## Exportar documentos

### Backup personal

Recomendación para empleados:
1. Descarga todos tus documentos importantes
2. Guárdalos en tu ordenador/nube personal
3. Especialmente al finalizar relación laboral

### Para auditorías

Administradores pueden exportar:
- Todos los documentos de un empleado
- Todos los contratos de la empresa
- Todas las nóminas de un año
- Para auditorías legales o internas

---

## Preguntas frecuentes

### ¿Puedo subir documentos yo mismo?

Normalmente no, solo visualizarlos. Los documentos oficiales los sube RRHH/Administración. Algunos sistemas permiten que empleados suban en carpetas específicas (ej: "Justificantes médicos").

### ¿Cuánto tiempo se conservan?

Mínimo 4 años (obligación legal). Después pueden conservarse más tiempo según política de empresa.

### ¿Puedo eliminar un documento?

No directamente. Solicita eliminación a Administración explicando el motivo (ej: documento duplicado, incorrecto).

### ¿Los documentos están encriptados?

Sí, todos los archivos se almacenan cifrados y se transmiten por conexión segura HTTPS.

---

## Guías relacionadas

- 👉 [Dar de Alta Empleados](/guias-por-rol/administrador/dar-alta-empleados/)
- 👉 [Normativa Legal](/normativa-legal/)
