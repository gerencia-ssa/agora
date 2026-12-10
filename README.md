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

- Lee **en vivo** la pestaña *Programación Capacitaciones* de la hoja de captura (debe seguir compartida como «Cualquier persona con el enlace puede ver»). No guarda datos en el repositorio.
- Para cambiar la hoja o la pestaña: abra `capacitaciones/index.html`, busque `CONFIGURACIÓN` y edite `FUENTE` (`id` de la hoja, `gid` de la pestaña y su nombre en `hoja`). Si se mueven o agregan columnas, actualice también `ENCABEZADOS`.
- Las columnas se reconocen por su encabezado: los tópicos son las columnas entre «Acompañamiento a programas» y «Entorno intervenido»; la población objetivo, las columnas después de «Distrito». Si se agrega un tópico nuevo en ese rango, aparece solo en el tablero.
