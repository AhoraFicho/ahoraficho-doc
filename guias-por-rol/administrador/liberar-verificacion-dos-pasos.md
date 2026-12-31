---
layout: default
title: Liberar verificación en dos pasos
parent: Administrador
grand_parent: Guías por Rol
nav_order: 14
---

# Liberar la verificación en dos pasos de un trabajador
{: .no_toc }

Qué hacer cuando un trabajador pierde el acceso a su app autenticadora y no puede completar la verificación en dos pasos.
{: .fs-6 .fw-300 }

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Cuándo usarlo

Un trabajador con **verificación en dos pasos activada** necesita un código de su app autenticadora (o un código de recuperación) para iniciar sesión. Si **pierde el móvil**, lo **cambia** o ha **agotado sus códigos de recuperación** sin generar otros nuevos, no podrá entrar a su cuenta por sí mismo.

En ese caso, como administrador puedes **liberar su verificación en dos pasos** para que vuelva a configurarla desde cero en su perfil.

{: .note }
> Liberar el 2FA **no desactiva la cuenta ni cambia su contraseña**: solo elimina la protección de dos pasos. El trabajador puede iniciar sesión con su contraseña y configurar de nuevo la verificación desde **Mi Perfil**.

---

## Cómo liberar la verificación en dos pasos

1. Ve a **Configuraciones** → **Trabajadores**
2. Localiza al trabajador en la lista (los trabajadores con 2FA activado muestran una etiqueta **2FA** junto a su nombre)
3. Pulsa el **menú de tres puntos** de su fila
4. Pulsa **Liberar verificación en dos pasos**
5. Lee el aviso y pulsa **Sí, liberar** para confirmar

La opción solo aparece en el menú de los trabajadores que tienen la verificación en dos pasos activada.

{: .important }
> Al liberar la verificación en dos pasos:
> - El trabajador deja de necesitar el código para iniciar sesión
> - **Se cierran sus sesiones activas** en web y app
> - La **app autenticadora deja de funcionar** con la configuración anterior (la clave se regenera)
> - Sus **códigos de recuperación anteriores quedan invalidados**
> - Los navegadores que tenía marcados como "recordar dispositivo" se olvidan

---

## Qué debe hacer después el trabajador

1. Inicia sesión con su usuario y contraseña
2. Ve a **Mi Perfil** → **Verificación en dos pasos**
3. Pulsa **Configurar ahora**, escanea el nuevo código QR con la app de su móvil y guarda los nuevos códigos de recuperación

---

## Seguridad

- La acción requiere **confirmación explícita** y queda registrada en la telemetría
- Solo pueden liberar la verificación en dos pasos el **Administrador de la empresa** (para sus trabajadores) y el **SuperAdmin**
- Si el trabajador no reconoce esta operación, puede haber intentado alguien más acceder a su cuenta: revísala con él

---

## Preguntas frecuentes

### ¿El trabajador pierde su contraseña?

No. Liberar la verificación en dos pasos solo afecta al segundo factor. Su contraseña sigue siendo la misma.

### ¿Puedo deshacerlo?

No hay que deshacer nada: el trabajador vuelve a activar la verificación en dos pasos desde su perfil en menos de un minuto (ver [Mi Perfil](/guias-por-rol/empleado/mi-perfil/)).

### ¿Debo liberar el 2FA si el trabajador solo olvidó una contraseña?

No. Si olvida la contraseña usa **¿Olvidaste tu contraseña?** en la pantalla de acceso. La liberación es solo cuando no puede pasar el segundo paso de la verificación.

---

## Guías relacionadas

- 👉 [Mi Perfil del empleado](/guias-por-rol/empleado/mi-perfil/)
- 👉 [Desactivar empleados](/guias-por-rol/administrador/desactivar-empleados/)
- 👉 [Preguntas frecuentes](/preguntas-frecuentes/)
