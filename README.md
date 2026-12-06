<p align="center">
  <img src="docs/img/icon-512.png" width="160" alt="Ícono Sr. y Sra. Sin TACC">
</p>

<h1 align="center">Presupuestos · Sr. y Sra. Sin TACC</h1>

<p align="center">
  App Android para crear presupuestos, exportarlos en PDF y enviarlos por WhatsApp.<br>
  Avellaneda, Santa Fe · WhatsApp 3482-538694
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Descargar última versión" src="https://img.shields.io/github/v/release/Sabalero23/SrySraSinTACC?label=descargar&color=E51D2A"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-35B85A">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-E8C63D">
</p>

---

## Qué hace

- **Presupuestos en minutos:** cliente, productos del catálogo o renglones libres, cantidades con decimales, descuentos, adicionales, envío, mano de obra, anticipo y saldo calculados solos.
- **PDF profesional:** hoja A4 con logo, datos del emprendimiento, detalle, totales, condiciones y medios de pago. Vista previa dentro de la app.
- **Envío por WhatsApp:** abre WhatsApp o WhatsApp Business con el PDF adjunto y un mensaje editable. También se puede compartir por mail, Drive u otras apps.
- **Clientes** con historial de presupuestos y acceso directo a su WhatsApp.
- **Catálogo** de productos y servicios con categorías, variantes e imágenes; importación desde CSV (Excel / Google Sheets).
- **Costos y rentabilidad** solo para uso interno: nunca aparecen en el PDF.
- **Seguimiento:** borrador, preparado, compartido, aceptado, rechazado y vencido.
- **Respaldo:** exportar e importar todos los datos en un archivo .zip.
- **Actualizaciones automáticas** desde este repositorio.
- **Sin internet** para trabajar: todo se guarda en el teléfono.

## Instalar

1. Entrá a **[Releases](../../releases/latest)** y descargá `SrySraSinTACC-vX.Y.Z.apk` desde *Assets*.
2. Abrí el archivo en el teléfono. Si Android lo pide, tocá **Configuración → Permitir de esta fuente** y volvé.
3. Tocá **Instalar**.

Requiere **Android 8.0** o superior.

## Actualizar

La app busca versiones nuevas al abrirse (cada 12 horas como máximo). También podés hacerlo en
**Configuración → Actualizaciones → Buscar actualizaciones**.

Cuando hay una versión nueva, muestra las novedades y, al tocar **Actualizar**, la descarga, la verifica y abre el
instalador de Android. **Los datos se conservan.** La primera vez, Android puede pedir permiso para que la app
instale actualizaciones.

## Privacidad y permisos

Los clientes, productos y presupuestos **se guardan solo en el teléfono**. La app no tiene cuentas ni servidor propio.

| Permiso | Para qué |
|---|---|
| Internet | Solo para consultar este repositorio y descargar actualizaciones. No se envía ningún dato del negocio. |
| Instalar apps | Para abrir el instalador de Android con la actualización descargada. La instalación la confirma la persona. |

Las imágenes se eligen con el selector de fotos del sistema y los archivos con el selector de documentos: la app no pide acceso a la galería ni al almacenamiento.

## Para desarrolladores

- **Stack:** Kotlin 2.0 · Jetpack Compose · Material 3 · Room · MVVM · minSdk 26 / targetSdk 35.
- **Compilar:** abrir el proyecto en Android Studio y ejecutar, o `./gradlew assembleDebug`.
- **Pruebas:** `./gradlew testDebugUnitTest` y `./gradlew connectedDebugAndroidTest`.
- **Arquitectura, modelo de datos y pruebas:** [docs/DESARROLLO.md](docs/DESARROLLO.md).
- **Publicar versiones y firma:** [docs/RELEASES.md](docs/RELEASES.md).
- **Historial de cambios:** [CHANGELOG.md](CHANGELOG.md).

---

<p align="center">Hecho en Santa Fe, Argentina.</p>
