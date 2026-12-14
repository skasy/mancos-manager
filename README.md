# MANCOS Manager — versión inicial
Bot de Telegram para entrenamientos y partido oficial. Requiere Node.js y Cloudflare Workers + D1.

1. Subir estos archivos al repositorio privado skasy/mancos-manager.
2. En un terminal dentro de la carpeta: `npx wrangler login` y `npx wrangler d1 create mancos-manager`. Copiar el database_id devuelto a wrangler.toml.
3. Ejecutar `npx wrangler d1 execute mancos-manager --remote --file=schema.sql` y `npx wrangler deploy`.
4. Configurar secretos con `npx wrangler secret put BOT_TOKEN`, `npx wrangler secret put WEBHOOK_SECRET` (cadena aleatoria de letras y números) y `npx wrangler secret put ADMIN_ID` (ID numérico de tu cuenta Telegram; provisionalmente 0 hasta obtenerlo con /miid).
5. Registrar webhook desde PowerShell, sustituyendo los valores localmente (no publicar ni compartir los secretos):

```powershell
$token = Read-Host 'Token del bot'
$secret = Read-Host 'Secreto webhook'
$url = Read-Host 'URL HTTPS del Worker'
Invoke-RestMethod -Method Post -Uri "https://api.telegram.org/bot$token/setWebhook" -ContentType 'application/json' -Body (@{url=$url;secret_token=$secret;allowed_updates=@('message','poll_answer')} | ConvertTo-Json)
```
6. Abrir @MANCOSManagerBot en privado, enviar /miid y configurar ADMIN_ID con el número recibido. En el grupo general enviar /general@MANCOSManagerBot y en el grupo VR /vr@MANCOSManagerBot. En privado enviar /estado y /ayuda.
7. Probar primero en grupos de prueba. Enviar una foto en privado para fijar imagen de entrenamientos. /martes y /jueves publican inmediatamente la siguiente fecha correspondiente (incluido hoy). /partido seguido de datos publica en VR. /resultados muestra las últimas cinco encuestas y /cerrar ID cierra una.

Los lunes a las 09:00 de Madrid se publican automáticamente las dos encuestas de entrenamiento. La imagen se envía como mensaje separado antes de la encuesta. Los votos son públicos y modificables. El historial registra respuestas, no asistencia real. Esta versión no incluye panel web, recordatorios, imagen específica del partido ni edición de convocatorias. No se ha probado contra Telegram o Cloudflare reales. No compartir tokens. Los resultados contienen nombres de jugadores: limitar el acceso al administrador y comunicar el registro a los participantes.
