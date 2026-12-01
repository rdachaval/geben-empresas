# Empresas y mayoristas · Geben Argentina

Página para empresas, instituciones, consorcios y mayoristas, con formulario de cotización. Se publica con GitHub Pages en https://empresas.gebenargentina.com.

El formulario manda las consultas a un Apps Script ligado a la planilla "Consultas de empresas" (Geben Compartido → Ventas), que escribe una fila por consulta y avisa por mail. El script y las instrucciones están en el vault: `Projects/Publicidad In-House/landing-empresas/`.

En `index.html`, arriba del script del final:
- `ENDPOINT`: la URL de la aplicación web del Apps Script (termina en `/exec`).
- `GOOGLE_ADS_CONSULTA` y `GOOGLE_ADS_WHATSAPP`: las conversiones de Google Ads (`AW-781590286/etiqueta`). Vacías, no se mandan.
