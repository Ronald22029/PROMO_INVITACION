# PROMO_INVITACION

Invitación digital de graduación, femenina y elegante. Solo web pública; sin confirmación de asistencia, estadísticas, administración, formularios ni base de datos.

## Vista local

Ejecutar desde la raíz: `python -m http.server 8000 --directory public` y abrir http://localhost:8000.

## Personalizar

Editar `public/config.js`. Jimena es un nombre provisional. Introducir nombre, título, fecha ISO 8601 con zona -04:00, horarios y ubicaciones reales. Agregar fotografías propias en public/media y configurar heroPhoto y gallery. La cuenta regresiva, galería, mapas y calendario se habilitan al proporcionar los datos. El enlace puede incluir ?invitado=Nombre para mostrar un saludo personalizado sin guardar datos.

El instrumental original se sintetiza en el navegador al abrir la invitación; puede sustituirse por un MP3 autorizado configurando music. No hay recopilación de visitas.

## Despliegue

Cloudflare Workers & Pages: conectar este repositorio, seleccionar main y configurar comando de despliegue `npx wrangler deploy`. No se requiere compilación de frontend. El archivo wrangler.jsonc declara los archivos estáticos. Alternativamente, desde la terminal local, `npx wrangler login` y `npx wrangler deploy`.

No publicar fotografías personales sin permiso. El repositorio es público. No incluir secretos.
