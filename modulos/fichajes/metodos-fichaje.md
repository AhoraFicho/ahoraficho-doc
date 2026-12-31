---
layout: default
title: Métodos de Fichaje
parent: Fichajes
nav_order: 1
---

# Métodos de Fichaje
{: .no_toc }

AhoraFicho ofrece 5 métodos diferentes para que los empleados registren su entrada y salida. Cada método está diseñado para diferentes entornos de trabajo y necesidades.
{: .fs-6 .fw-300 }

---

## Contenido
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .important }
> **Conexión a internet**: Todos los métodos de fichaje requieren conexión a internet en el momento del fichaje. No existe modo offline: el fichaje se registra en el servidor de forma inmediata.

---

## Comparativa de métodos

| Método | Velocidad | Requiere | Ideal para |
|--------|-----------|----------|------------|
| **🌐 Web** | ⭐⭐⭐ | Usuario + contraseña | Oficinas con ordenador |
| **📱 App Móvil** | ⭐⭐⭐⭐ | App instalada | Teletrabajo, movilidad |
| **🔢 PIN** | ⭐⭐⭐⭐⭐ | Solo PIN (6 dígitos) | Fábricas, almacenes |
| **🏷️ RFID** | ⭐⭐⭐⭐⭐ | Tarjeta/llavero | Oficinas grandes, hoteles |
| **📷 QR** | ⭐⭐⭐⭐⭐ | App o web + escanear el terminal | Entradas con terminal QR y plantilla con móvil |

Cada trabajador puede tener habilitados uno o varios métodos: el Administrador los configura en la ficha del empleado (alta o edición).

---

## 1. 🌐 Fichaje Web

Fichar desde el navegador accediendo a la plataforma web.

### Cómo funciona

1. Abre tu navegador (Chrome, Firefox, Edge, Safari)
2. Ve a la url de tu empresa, por ejemplo: **demo.ahoraficho.es**
3. Inicia sesión con tu usuario y contraseña
4. Pulsa el botón de fichaje de la barra superior: **"Iniciar jornada"**, **"Iniciar pausa"**, **"Terminar pausa"**, **"Finalizar jornada"** o **"Fichar ahora"**, según el momento del día

<!-- ![Fichaje web](/assets/images/placeholder-fichaje-web.png) -->

### El botón se adapta a tu horario

El botón cambia automáticamente según tus fichajes de hoy y tu horario:

| Situación | Botón |
|-----------|-------|
| Primer fichaje del día | **Iniciar jornada** |
| Pausa (salida intermedia) | **Iniciar pausa** |
| Volver de la pausa | **Terminar pausa** |
| Último fichaje del día | **Finalizar jornada** |
| Jornada ya completa (horas extra) | **Fichar ahora** |

### Registro de jornada en un paso

Si tu empresa ha activado el **fichaje en un paso** en tu horario, en lugar del botón habitual verás **"Registrar Jornada"**: se abre un modal con los bloques de tu horario de hoy, que puedes ajustar antes de confirmar. Al confirmar se registran todos los fichajes del día de una sola vez.

{: .tip }
> Si recibes un **recordatorio de que no has fichado** (notificación push o email), al abrirlo se abre directamente este mismo modal, como si hubieras pulsado **"Registrar Jornada"** tú mismo. Solo aplica si tu horario usa el fichaje en un paso; si no, el enlace te lleva a la pantalla de fichajes de siempre.

### Ventajas

✅ No requiere instalar nada
✅ Funciona en cualquier ordenador con internet
✅ Muestra el estado de tu jornada en todo momento

### Desventajas

❌ Requiere escribir usuario y contraseña (a menos que guardes sesión)
❌ Más lento que PIN o RFID

### Ideal para

- Empleados con ordenador de sobremesa en oficina
- Trabajadores con tareas administrativas
- Teletrabajo desde casa

{: .tip }
> **Consejo**: Guarda la url de tu empresa como marcador/favorito en tu navegador para acceder rápidamente.

---

## 2. 📱 Fichaje App Móvil

Fichar desde la aplicación móvil de AhoraFicho en tu smartphone.

### Cómo funciona

1. Descarga la app **AhoraFicho** desde Google Play (Android) o App Store (iOS)
2. Inicia sesión con tu usuario y contraseña (o escanea el código QR de configuración desde la web)
3. Abre la app
4. Toca el botón grande de fichaje
5. ¡Fichaje registrado!

<!-- ![Fichaje app móvil](/assets/images/placeholder-fichaje-app.png) -->

### Ventajas

✅ Muy rápido (la app se abre al instante)
✅ Puede usar **GPS** para verificar ubicación
✅ Recibes notificaciones push (recordatorios, aprobaciones, alertas)
✅ Mismo botón adaptativo que la web

### Desventajas

❌ Requiere instalación previa
❌ Consume batería si usa GPS constantemente
❌ Necesita smartphone personal o corporativo
❌ **Requiere conexión a internet** (datos móviles o WiFi)

### Ideal para

- Empleados en teletrabajo
- Comerciales que viajan
- Equipos de campo
- Trabajadores sin ordenador fijo
- Cualquier empleado con smartphone

{: .important }
> **Geolocalización**: Si tu empresa tiene activado el control por GPS, la plataforma verificará que estés en la ubicación correcta antes de permitir fichar **desde el móvil** (app o navegador móvil): los ordenadores de sobremesa no disponen de GPS y en ellos no se exige ubicación. Antes de registrar el fichaje verás una **confirmación con la dirección que se va a registrar** y la precisión del GPS (por ejemplo, *"Precisión: ±40 metros"*): comprueba que la dirección es la correcta y pulsa **"Confirmar y fichar"**. A los pocos segundos de empezar la lectura se ofrece esa misma confirmación, así que si la ubicación ya es correcta puedes registrar el fichaje al instante; si prefieres una lectura más precisa, pulsa **"Esperar más precisa"**. Si la señal GPS es débil (por ejemplo, en un interior o con el GPS desactivado, donde el móvil puede ubicarte por antenas con un error de cientos de metros), el fichaje **no se permite** hasta obtener una lectura más precisa: pulsa **"Reintentar"** y, si estás en un interior, acércate a una ventana o sal al exterior. Si el móvil se está ubicando por la red en lugar de por GPS (errores de kilómetros), el aviso te mostrará **los pasos exactos para activar el GPS** según tu dispositivo. También verás un aviso si la ubicación obtenida queda fuera del radio de tu centro de trabajo.

{: .tip }
> Si la dirección que aparece en la confirmación **no es la correcta** (por ejemplo, aparece un pueblo vecino), no confirmes el fichaje: pulsa **"Volver a intentar"** para obtener una nueva lectura GPS.

👉 [Ver guía: Descarga App Móvil](/primeros-pasos/descarga-app-movil/)

---

## 3. 🔢 Fichaje PIN

Fichar usando un código PIN de 6 dígitos en un terminal compartido (tablet u ordenador en modo kiosco).

### Cómo funciona

1. Accede al terminal de fichaje
2. La pantalla muestra un **teclado numérico**
3. Introduce tu **PIN de 6 dígitos** (ej: 123456)
4. El sistema valida el PIN y muestra un resumen: tu nombre, **"Tiempo trabajado hoy"** y tus **"Fichajes de hoy"**
5. Pulsa el botón de fichaje y verás la confirmación **"Fichaje registrado"** con la hora

<!-- ![Fichaje PIN](/assets/images/placeholder-fichaje-pin.png) -->

### ¿Dónde está mi PIN?

Tu PIN de terminal se define cuando el Administrador te da de alta (o al importar empleados masivamente). No puedes cambiarlo tú mismo: si lo olvidas, pide a tu Administrador que te asigne uno nuevo.

### Solicitar un cambio de fichaje desde el terminal

En el resumen que aparece tras introducir tu PIN, cada fichaje de hoy lleva un **icono de lápiz**: al pulsarlo puedes solicitar un **cambio de fichaje** directamente desde el terminal.

1. Pulsa el **lápiz** junto al fichaje que quieres modificar
2. Se abre una ventana con la **"Hora original"** del fichaje
3. Indica la **"Nueva hora"** correcta
4. Escribe el **motivo** del cambio (obligatorio, máximo 500 caracteres)
5. Pulsa **"Guardar"**: verás la confirmación de que la solicitud se ha enviado y volverás al resumen para seguir fichando con normalidad

La solicitud queda **pendiente de validación**: la revisará un validador o administrador igual que las solicitudes hechas desde **"Mis Fichajes"**. Mientras una solicitud está pendiente, el fichaje muestra un **icono de reloj de arena** en lugar del lápiz y no admite solicitar otro cambio hasta que se valide o rechace.

{: .tip }
> Si te equivocas al fichar en el terminal (por ejemplo, fichaste la salida en lugar de la entrada), no necesitas ir a un ordenador: pide el cambio allí mismo desde el lápiz.

### Ventajas

✅ **Muy rápido**: Fichar en 3 segundos
✅ No requiere login completo
✅ No necesita smartphone personal
✅ Un terminal sirve para todos
✅ Muestra el tiempo trabajado del día al fichar

### Desventajas

❌ Requiere un terminal fijo compartido
❌ Puede haber colas si hay muchos empleados
❌ Hay que recordar el PIN
❌ Riesgo de que alguien vea tu PIN

### Ideal para

- **Fábricas** con muchos operarios
- **Almacenes** y centros logísticos
- **Cocinas** industriales
- **Tiendas** físicas
- Cualquier lugar donde los empleados no tengan ordenador o móvil durante el trabajo

### Configurar terminal PIN

**Para Administradores:**
1. Ve a **"Configuraciones"** → **"Dispositivos"**
2. Registra un nuevo dispositivo: el sistema genera los tokens de acceso del terminal
3. Abre en el dispositivo la url del terminal (formato `/AccessEntry/Terminal/{token}?secToken={tokenSeguridad}`)
4. La pantalla queda en **modo kiosco**: teclado numérico de PIN a pantalla completa, sin acceso a ninguna otra función
5. Coloca el terminal en un lugar accesible para todos

{: .warning }
> **Seguridad**: El terminal en modo kiosco no permite acceder a ninguna otra función de la plataforma. Solo fichar con PIN.

---

## 4. 🏷️ Fichaje RFID

Fichar acercando una tarjeta o llavero RFID a un lector conectado a un terminal registrado.

### Cómo funciona

1. Tu empresa instala un **lector RFID** conectado a un terminal registrado en **"Configuraciones" → "Dispositivos"**
2. Cada empleado recibe una **tarjeta** o **llavero RFID** personal, cuyo identificador (Tag RFID) se da de alta en su ficha
3. El empleado acerca su tarjeta al lector (sin tocar)
4. El fichaje se registra y el terminal muestra el resultado

<!-- ![Fichaje RFID](/assets/images/placeholder-fichaje-rfid.png) -->

### Ventajas

✅ **Rapidísimo**: 1 segundo
✅ **Sin contacto**: Solo acercar la tarjeta
✅ Muy profesional y moderno
✅ No requiere batería ni carga (tarjetas pasivas)
✅ Duradero (tarjetas duran años)
✅ Puede integrarse con control de acceso (puertas)

### Desventajas

❌ **Requiere hardware**: Lector RFID y terminal (coste adicional)
❌ Requiere tarjetas/llaveros para cada empleado
❌ Si pierdes la tarjeta, no puedes fichar hasta tener otra
❌ Instalación inicial más compleja

### Ideal para

- **Oficinas grandes** (50+ empleados)
- **Hoteles** y resorts
- **Hospitales** y centros médicos
- **Edificios corporativos**
- Empresas que quieren control de acceso integrado

### Tipos de tarjetas RFID

| Tipo | Formato | Uso |
|------|---------|-----|
| **Tarjeta** | Tamaño tarjeta crédito | Llevar en cartera |
| **Llavero** | Llavero pequeño | Llevar con llaves |
| **Pulsera** | Pulsera silicona | Hospitales, eventos |
| **Pegatina** | Adhesivo redondo | Pegar en móvil, casco |

### Adquirir sistema RFID

{: .note }
> **Contacta con soporte**: Para instalar sistema RFID, contacta con soporte@ahoraficho.es. Te asesoraremos sobre el hardware compatible y la configuración.

---

## 5. 📷 Fichaje QR

Fichar escaneando con la app o la web el **código QR rotativo** que muestra un terminal en la entrada de la empresa. El código **cambia solo cada pocos segundos**, por lo que una foto o captura del QR deja de servir casi al instante.

{: .important }
> **El QR no identifica a nadie**: el código solo identifica al **terminal** y al momento del día. Tu identidad viene de tu **sesión** en la app o la web. Esto significa que nadie puede fichar por ti escaneando el QR (o una foto del QR): siempre se registra el fichaje de quien escanea.

### Cómo funciona

1. Tu Administrador habilita el **Fichaje QR** en tu ficha y coloca un **terminal QR** (tablet, TV u ordenador) mostrando el código en la entrada
2. Abre la app o la web y pulsa el botón de fichaje de la barra superior
3. Si tienes varios métodos habilitados, se abre una ventana para elegir: **"Fichar normal"** o **"Escanear código QR"**; si solo tienes el QR, se abre directamente la cámara
4. **Apunta la cámara** al código QR del terminal
5. En un par de segundos verás la confirmación **"Fichaje registrado"** con la hora, y tus fichajes se actualizan al momento

<!-- ![Fichaje QR](/assets/images/placeholder-fichaje-qr.png) -->

### ¿Por qué el código cambia cada pocos segundos?

El terminal muestra un código distinto cada pocos segundos, y el servidor solo acepta el código **vigente en ese instante** (con unos segundos de margen). Así:

- 📷 **Una foto del QR no sirve**: en cuanto pase el momento, el código está caducado
- 🔐 **El código no se puede fabricar**: los códigos los genera el servidor con un secreto que nunca sale de él
- 👤 **No suplanta a nadie**: el fichaje se registra siempre para la persona autenticada que escanea

### Requisitos

- Tener la **sesión iniciada** en la app o la web
- **Permiso de cámara** para la app o el navegador (la app móvil ya lo gestiona)
- **Conexión a internet** en el momento del fichaje
- El navegador web exige una **conexión segura (HTTPS)** para usar la cámara

### Ventajas

✅ **Rápido**: escanear y listo, sin PIN ni contraseñas
✅ **Sin contacto** ni hardware adicional en el móvil del trabajador
✅ Un solo terminal QR sirve para toda la plantilla
✅ El código caducado no sirve para nada: **anti foto y anti reenvío**

### Desventajas

❌ Requiere un terminal (tablet/TV/ordenador) dedicado en la entrada
❌ Necesitas tener la sesión iniciada en tu app o web
❌ No disponible si tu horario usa el **fichaje en un paso** (en ese caso se registra la jornada desde el botón **"Registrar Jornada"**)

### Ideal para

- Empresas que quieren un fichaje **rápido y sin contactos** en la entrada
- Plantillas con **smartphone** que no quieren depender de tarjetas ni PINs
- Entradas donde ya hay una pantalla o tablet disponible

### Configurar el terminal QR

**Para Administradores:**
1. Ve a **"Configuraciones"** → **"Dispositivos"** y crea un dispositivo con modo **"Terminal QR (fichaje rotativo)"** asociado al edificio de la entrada
2. Abre en el tablet/TV/ordenador la url del dispositivo (el mismo QR de dispositivo que en los demás terminales) y pulsa a pantalla completa: la pantalla queda en **modo kiosco** mostrando el reloj y el QR rotativo, sin acceso a ninguna otra función
3. Habilita el **Fichaje QR** en la ficha de cada trabajador que vaya a usarlo

{: .tip }
> Al guardar un dispositivo en modo **Terminal QR**, el sistema genera automáticamente su secreto de firma: no hay que configurar nada más.

{: .note }
> **No confundir**: El código QR de **"Descargar APP"** sirve para **configurar y acceder a la app móvil**, no para fichar. Ver [Descarga App Móvil](/primeros-pasos/descarga-app-movil/).

---

## Comparativa técnica

### Requisitos de cada método

| Método | Hardware | Software | Internet | Coste adicional |
|--------|----------|----------|----------|-----------------|
| **Web** | Ordenador/móvil | Navegador | ✅ Sí | No |
| **App Móvil** | Smartphone | App instalada | ✅ Sí | No |
| **PIN** | Terminal compartido | Navegador (modo kiosco) | ✅ Sí | Dispositivo terminal |
| **RFID** | Lector RFID + terminal | — | ✅ Sí | Lector + tarjetas |
| **QR** | Terminal con pantalla (tablet/TV/ordenador) | Navegador (modo kiosco) | ✅ Sí | Dispositivo terminal |

### Velocidad de fichaje

1. **RFID**: 1 segundo ⚡⚡⚡⚡⚡
2. **QR**: 3-5 segundos ⚡⚡⚡⚡⚡
3. **PIN**: 3 segundos ⚡⚡⚡⚡
4. **App Móvil**: 5 segundos ⚡⚡⚡⚡
5. **Web**: 10 segundos ⚡⚡⭐

---

## Combinar varios métodos

Las empresas pueden habilitar **múltiples métodos** simultáneamente, incluso distintos métodos para cada trabajador:

**Ejemplo: Oficina + Teletrabajo**
- Empleados en oficina: PIN en terminal (rápido)
- Empleados en remoto: App móvil (con GPS)

**Ejemplo: Fábrica con turnos**
- Operarios: PIN en terminal en entrada
- Supervisores: App móvil para moverse por planta
- Oficinistas: Web desde sus ordenadores

{: .tip }
> **Flexibilidad**: Cada empleado puede usar cualquiera de los métodos que tenga habilitados según donde esté trabajando ese día.

---

## Habilitar métodos por trabajador

**Para Administradores:**

Los métodos se habilitan **por empleado**, no globalmente:

- En el **alta de trabajador** (sección **"Métodos de Fichaje Permitidos"**): Fichaje Web y Fichaje Móvil vienen activados por defecto; Fichaje PIN y Fichaje RFID se activan introduciendo el PIN de 6 dígitos o el Tag RFID, y **Fichaje QR** se activa con su check (no requiere ningún dato adicional).
- En la **edición del trabajador** (Configuraciones → Trabajadores → Editar): se pueden activar o desactivar los métodos en cualquier momento, incluido el **Fichaje QR**.

El **Fichaje QR** no requiere dar de alta ningún dato personal (ni PIN ni tarjeta): basta con activar el check en la ficha del trabajador y tener un terminal QR creado. Quien lo tenga activo verá la opción de **escanear el QR** al pulsar el botón de fichaje.

👉 [Ver guía: Dar de Alta Empleados](/guias-por-rol/administrador/dar-alta-empleados/)

---

## Preguntas frecuentes

### ¿Puedo usar diferentes métodos en diferentes días?

Sí, puedes fichar con cualquier método que tengas habilitado.

### ¿Qué método es más seguro?

Todos son seguros. RFID es más difícil de suplantar que el PIN (que alguien podría ver al marcarlo).

### ¿Pueden pasarme el QR por foto para fichar por mí?

No. El código QR rotativo **no contiene tu identidad**: solo identifica al terminal y al momento. El fichaje se registra siempre para la persona con **sesión iniciada** que escanea, y el código de una foto **caduca a los pocos segundos**.

### ¿El PIN puede repetirse entre empleados?

No, cada trabajador tiene su propio PIN de 6 dígitos.

### ¿Puedo cambiar mi PIN?

No desde la aplicación. Solicita a tu Administrador que te asigne un PIN nuevo.

### ¿Qué pasa si pierdo mi tarjeta RFID?

Informa inmediatamente a tu Administrador para que te asigne un nuevo Tag RFID.

### ¿Necesito internet para fichar?

Sí, todos los métodos requieren conexión a internet en el momento del fichaje.

---

## ¿Necesitas ayuda?

Si tienes dudas sobre los métodos de fichaje:

- 📧 Email: soporte@ahoraficho.es
- 💬 [Preguntas Frecuentes](/preguntas-frecuentes/)

---

## Guías relacionadas

- 👉 [Primer Fichaje](/primeros-pasos/primer-fichaje/)
- 👉 [Descarga App Móvil](/primeros-pasos/descarga-app-movil/)
- 👉 [Consultar Mis Fichajes](/guias-por-rol/empleado/consultar-mis-fichajes/)
- 👉 [Aprobar Cambios de Fichaje](/guias-por-rol/validador/aprobar-cambios-fichaje/)
- 👉 [Gestión de Edificios](/guias-por-rol/administrador/gestion-edificios/)
- 👉 [Módulo de Fichajes](/modulos/fichajes/)
