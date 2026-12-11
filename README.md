# ÁGORA · SNSP Morelos

**Acceso a la Gestión Operativa y Rectoría Administrativa**
Portal de aplicativos y estrategias paralelas del Servicio Nacional de Salud Pública · Coordinación Estatal Morelos.

Página estática publicada con GitHub Pages. No contiene datos personales, contraseñas ni identificadores de hojas o carpetas: solo la interfaz y las ligas públicas de cada aplicativo.

## Cómo actualizar ligas, aplicativos o avisos

1. Abra `index.html` en GitHub y presione el lápiz ✏️ (*Edit this file*).
2. Con **Ctrl+F** busque la sección que necesita:
   - `CONFIGURACIÓN DE ÁGORA` → inicio de la configuración.
   - `APLICATIVOS` → tarjetas de la pestaña Aplicativos (`url`, `estado`, `acceso`).
   - `ESTRATEGIAS PARALELAS` → `estado: "vigente"` o `"cerrada"`, fechas de `inicio` y `cierre`.
   - `DESTACADOS` → carrusel de Avisos importantes (admite imagen de Google Drive).
   - `AVISOS` → panel lateral de avisos.
3. Presione **Commit changes…** → **Commit changes**. La página se actualiza sola en 1 a 2 minutos.

## Reglas del repositorio

- No subir `Code.gs`, hojas de cálculo, rúbricas, oficios ni archivos con datos personales.
- Cada cambio queda registrado en el historial (pestaña *Commits*); se puede regresar a una versión anterior.

## Aplicativo: Capacitaciones impartidas por el SNSP 2026

Carpeta `capacitaciones/` → publicado en `snsp.website/agora/capacitaciones/`.

- **Acceso con contraseña.** La liga de la hoja de captura está cifrada con esa contraseña dentro de `index.html`; sin ella la página no sabe qué hoja leer. No se guarda ninguna contraseña en el repositorio.
- **Cambiar la contraseña o la hoja:** abra `snsp.website/agora/capacitaciones/clave.html`, capture la liga de la hoja (con la pestaña de la base de datos abierta) y la nueva contraseña; pegue el bloque generado en `index.html` donde dice `cifrado:` y haga *Commit*.
- Lee **en vivo** la pestaña de la base de datos (debe seguir compartida como «Cualquier persona con el enlace puede ver»). No guarda datos en el repositorio.
- Las columnas se reconocen por su encabezado: los tópicos son las columnas entre «Acompañamiento a programas» y «Entorno intervenido»; la población objetivo, las columnas después de «Distrito». Si se mueven o agregan columnas, actualice también `ENCABEZADOS` en `index.html`.

## Aplicativo: SIVI · Seguimiento de Vinculaciones Interinstitucionales

Carpeta `vinculaciones/` → publicado en `snsp.website/agora/vinculaciones/`.

- Lee y registra en el *Expediente de Alianzas Interinstitucionales SNSP Morelos 2026* mediante la aplicación web del archivo `SIVI.gs` del proyecto de Apps Script «Vinculaciones» de esa hoja (el código vive solo ahí, no en este repositorio). Tras editar `SIVI.gs`: Implementar ▸ Administrar implementaciones ▸ Editar ▸ Nueva versión (la URL no cambia).
- **Ingreso con clave**: la clave se valida en el servidor (propiedad `CLAVE_SIVI` del Apps Script); no se guarda en esta página. Para cambiarla: Apps Script del Expediente de Alianzas ▸ Configuración del proyecto ▸ Propiedades de las secuencias de comandos ▸ editar `CLAVE_SIVI` ▸ Guardar (aplica de inmediato, sin volver a implementar).
- Para conectar o cambiar el servicio: abra `vinculaciones/index.html`, busque `CONFIGURACIÓN` y pegue la URL `/exec` en `API_URL`. Mientras esté vacía, la página muestra «SIVI está en configuración».
- Cada alta o cambio queda en la pestaña *Bitácora SIVI* de la hoja, con el nombre de quien captura.
