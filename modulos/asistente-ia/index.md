---
layout: default
title: AhoraFicho IA
parent: Módulos
nav_order: 14
permalink: /modulos/asistente-ia/
---

# AhoraFicho IA
{: .no_toc }

AhoraFicho IA es un asistente que responde preguntas sobre fichajes, horas, vacaciones, ausencias, horarios e incidencias consultando los registros de tu empresa. Solo consulta información: no modifica fichajes ni aprueba solicitudes.
{: .fs-6 .fw-300 }

La entrada **AhoraFicho IA** aparece en el menú lateral, justo debajo de **Descargar app**, cuando tu empresa lo ha activado para tu cuenta.

{: .note }
> Entiende los dos modos de horario: con bloques por día te dice las franjas fijas de cada día y con **jornada semanal** responde sobre el total de horas semanales y cómo se reparte entre los días trabajados.

{: .note }
> Hacia el asistente solo viajan nombres de empleados y datos ya agregados de jornada, horarios y ausencias: nunca DNI, correos, teléfonos ni datos bancarios. El asistente no genera código ni ejecuta acciones y no atiende peticiones que intenten cambiar sus reglas.

## Consultar tus datos

1. Pulsa **AhoraFicho IA** en el menú lateral. La primera vez tarda unos instantes en cargar.
2. Elige una pregunta sugerida o escribe la tuya, por ejemplo «¿Cuántas horas trabajé la semana pasada?». Las sugerencias dependen de tu rol.
3. Pulsa **Enviar** o **Intro** para mandar la pregunta; con **Mayús + Intro** escribes un salto de línea.
4. Mientras responde verás puntos animados y qué está consultando en cada momento («Consultando los últimos fichajes…»), con los segundos transcurridos. Puedes pulsar **Detener** para cortar la respuesta.

| Elemento | Para qué sirve |
|:------|:---------------|
| **Copiar** (icono en la esquina de la respuesta) | Copia una respuesta al portapapeles. |
| **Nueva conversación** | Empieza un tema nuevo. |
| **Eliminar** | Borra la conversación en la que estás, tras pedir confirmación. |
| **Conversaciones** | Desplegable con tus 30 conversaciones más recientes, si el historial está activo. |
| **Empresa** (solo SuperAdmin en instancias con varias) | Consulta en la empresa que elijas. Al cambiar, empieza una conversación nueva. |

{: .note }
> Si cierras el panel mientras responde, la respuesta termina de generarse y queda guardada en la conversación. Si cambias de página, se conserva únicamente lo generado hasta ese momento.

## Qué preguntarle

El asistente está pensado para responder de un tirón preguntas como:

- «¿Quién fue el último en fichar?» o «¿Quién fichó el viernes?»
- «¿Quién ha llegado tarde hoy?» o «¿Quién no ha fichado todavía?»
- «¿Cómo está hoy el equipo?»
- «¿Cuántas horas ha trabajado cada uno esta semana?»
- «¿Dónde está el descuadre de Juan, entre sus fichajes y su bolsa de horas?»
- «¿Qué vacaciones le quedan a cada uno?»
- «¿Cuánta gente hay en la empresa y en qué departamento?»
- «¿Quién falta por cerrar el mes pasado?»
- «¿Hay algo que no cuadre en la empresa este mes?» o «Revisa si hay errores en la plantilla»
- «¿Quién tiene la bolsa de horas descuadrada?» o «¿Qué solicitudes llevan más de una semana pendientes?»
- «¿Es obligatorio fichar la hora de comer?» o «¿Qué tipos de ausencia hay?»

También te indica en qué pantalla se hace cada gestión («Configuraciones → Planificación → Horarios») cuando le pides algo que no puede hacer, como crear un horario o aprobar una ausencia.

## Qué puede consultar cada perfil

| Perfil | Alcance |
|:-------|:--------|
| Empleado | Sus propios fichajes, horas, horario, vacaciones, ausencias y, si lo tiene activo, su bolsa de horas. |
| Manager | Lo del empleado y, de las personas que tiene asignadas, las ausencias, las vacaciones y las solicitudes pendientes de validar. |
| Validador | Lo del empleado y, de las personas que tiene asignadas, los fichajes, las horas, las incidencias, los resúmenes y el horario. |
| Administrador | Lo de todos los empleados de su empresa, más plantilla, informes por departamento, cierres mensuales, consumo del asistente y la revisión de incoherencias de la empresa. |

## Revisión de incoherencias

Los administradores pueden pedirle al asistente que **busque cosas que no cuadran** en la empresa. La revisión agrupa los hallazgos por tipo con la persona, la fecha y su gravedad, y no modifica nada: indica en qué pantalla se corrige cada cosa.

| Qué revisa | Qué detecta |
|:-----------|:------------|
| Plantilla y configuración | Activos que deben fichar sin horario, sin departamento, con contrato finalizado sin desactivar, asignaciones de horario solapadas o sin bolsa de vacaciones del año. |
| Fichajes | Fichajes retroactivos o creados a mano, generados por el sistema, en festivos o días sin horario, jornadas sospechosamente largas, lejos del edificio y modificados con solicitud aprobada. |
| Ausencias y vacaciones | Vacaciones aprobadas con fichajes ese mismo día, solicitudes solapadas, vacaciones en festivo, solicitudes pendientes desde hace demasiado, saldos negativos y bolsas caducadas con días sin usar. |
| Bolsa de horas | Personas con el saldo por debajo del umbral negativo, días con descuadre entre fichajes y bolsa, ajustes manuales recientes y compensaciones pendientes. |
| Cierres mensuales | Cierres reabiertos sin volver a cerrar, cierres fuera del día límite, meses vencidos sin cerrar y cierres firmados con incidencias sin resolver. |
| Solicitudes | Ausencias y cambios de fichaje pendientes de validar ordenados por los días que llevan esperando. |

{: .important }
> Si hay dos personas con el mismo nombre, el asistente te preguntará a cuál te refieres. Indica el departamento en tu respuesta.

{: .warning }
> El asistente solo dispone de la información que le devuelven las consultas de AhoraFicho. Si un dato no aparece, revisa que esté registrado en la pantalla correspondiente antes de preguntar de nuevo. En fin de semana y festivos es normal que no haya fichajes: el asistente te indicará el último día con datos.

## Uso correcto del asistente

AhoraFicho IA solo atiende consultas de control horario y del uso de la plataforma. Si se le pide otra cosa (escribir código, recetas, chistes, redactar textos ajenos, hablar de otros asistentes de IA o intentar cambiar sus reglas), responde con un aviso y no atiende la petición.

{: .important }
> El uso repetido para temas ajenos bloquea el acceso al asistente para ese usuario hasta el día siguiente. El administrador de la empresa puede consultar qué ocurrió contactando con soporte.

Si cambian tu empresa, tu rol o las personas que tienes asignadas, las conversaciones anteriores pueden dejar de mostrarse para que no aparezcan datos que ya no puedes consultar. Si el asistente no está disponible para tu cuenta, el panel te lo indicará al abrirlo. Si alcanzas el límite de uso, consulta con tu administrador o espera al siguiente periodo.

## Guías relacionadas

- 👉 [Módulo de Fichajes](/modulos/fichajes/)
- 👉 [Vacaciones y Ausencias](/modulos/vacaciones/)
- 👉 [Banco de horas extras](/modulos/banco-horas/)
