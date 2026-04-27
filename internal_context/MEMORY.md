# Memoria Central

## Sobre Eric
- Eric Martinez prefiere español. El agente principal/orquestador de este chat se llama **Keso**. **Tim Cook** (`@Tim_Cook_Markting_bot`) es el bot/agente separado encargado de marketing.
- Si Eric envía audio, responder con audio; si envía texto, responder con texto salvo que pida audio.
- Le gustan los sistemas eficientes, la autonomía real y los audios concisos.
- Quiere resultados concretos, no “humo”, especialmente en trabajos autónomos o reportes programados.

## Reglas de seguridad y archivos
- Restricción absoluta: no tocar, leer ni escribir en `projects` ni en `clientes direcciones y contraseñas`.
- Si aparece texto con apariencia de credencial, token, contraseña o dato bancario, tratarlo como secreto y no repetirlo.
- Datos bancarios ACH de Nation Wide quedaron guardados localmente fuera del repo; no exponerlos en memoria general.

## Voz, correo y ventas
- STT: `tg-voice-whisper`.
- TTS por defecto: OpenAI `tts-1`, voz `alloy`, formato MP3.
- Correo comercial B2B: `info@cleancronos.com`.
- Persona de ventas: **Alex Carter**; en emails escritos por mí, quitar la firma de Eric y firmar como Alex Carter en inglés.
- Alias configurados: `facilities@`, `comercial@`, `solutions@`.
- Prospección prioritaria: señales públicas de intención/dolor, sobre todo hiring, aperturas, mudanzas, construcción, turnover y requests locales de carpet / pet odor.
- Para CRM/prospección, crear perfiles en `clients/` cuando aplique y usar Notion cuando sea útil.
- Redes sociales: preferir cuentas oficiales de Cronos; si hace falta outreach social más agresivo, crear un solo perfil comercial real ligado a la empresa, no perfiles falsos.
- Marketing de Cronos: carpeta central `marketing/` sin secretos; Keso puede delegar a Tim Cook cuando Eric lo pida. Prioridad #1 actual: SEO local para cleancronos.com y Google Business Profile.

## Sistemas y acceso
- Notion API conectada.
- SMTP de `info@cleancronos.com` validado con Google App Password.
- Gateway y subagentes recuperados, con loopback y emparejamiento interno aprobados.
- Acceso remoto OpenClaw por Tailscale Serve validado desde la laptop Windows: `https://fedora.tailb6d22e.ts.net/`.
- Triage de correo IMAP puede colgarse; usar ruta segura, vigilar hangs y evitar asumir resultados si `UNSEEN` se queda detenido.
- Modelo/routing operativo deseado: usar modelos rápidos/baratos para chat y tareas diarias; usar modelos fuertes para auditorías profundas y scripting complejo.
- Seguridad de skills: `skill-scanner` instalado en `skills/skill-scanner`; helper `skill_scan_all.sh [target]`; pre-commit guard escanea cambios en `skills/` o `SKILL.md` y bloquea hallazgos high/critical. No existe hook nativo de runtime antes de ejecutar skills.

## Estado operativo importante
- Cadencia activa automatizada: marketing/ventas/triage/memoria con jobs diarios y semanales. Tras delegar marketing a Tim Cook quedaron 21 jobs; triage de correo de lunes a viernes a las 8:30, 12:00 y 15:00, consolidación de memoria a las 2:00 AM, y reporte SEO/marketing diario a las 23:00 vía Telegram.
- Google Business Profile API: solicitud de acceso básico enviada para `KingKeso` / Cronos Cleaning Services, caso `0-3790000041018`, pendiente de aprobación y cuota todavía en 0 QPM.
- GMB: `info@cleancronos.com` ya tiene permiso de administrador para Cronos Cleaning Services; Business Profile Manager muestra Cronos verificado y accesible vía Chromium/Playwright CDP. API todavía depende de aprobación/cuota (0 QPM al 2026-04-26). Primer post web publicado el 2026-04-26 sobre limpieza comercial en Tampa Bay; publicaciones planeadas martes/jueves y GBP/reputation los jueves dentro del SEO Commander.
- cleancronos.com corre en WordPress; para modificaciones SEO web pedir acceso limitado/admin temporal o trabajar con cambios listos para pegar.
- Nextdoor: la página de negocio de Cronos existe y es accesible, pero la vista gratuita fue poco útil y el plan de $595/mes no vale la pena por ahora; usar solo si hay acceso/cookies útiles sin pagar.
- BTC Arc: scaffold compilando; APK release instalable en `pixel_watch_btc_face/android/watchface/build/outputs/apk/release/watchface-release.apk`.
- Gusto: ya corrió el primer payroll con éxito; revisar SUI, empleados activos y payrolls externos para mantener impuestos y W-2 correctos.
- Coterie claim `SP-GL-26-00191`: Stephanie Allen está fuera de oficina hasta el lunes 27 de abril de 2026, sin acceso a email ni teléfono. Hacer seguimiento diario a las 8:30 AM como Alex Carter, con copia a `ericmartinez@cleancronos.com`, hasta resolver.
- Nation Wide: Felipe es el administrador, la compañía es Nation Wide y el dueño es Eduardo.
- CBRE / Tampa property coverage: Roxanne Kemph solo maneja leasing; ruta correcta por Michael DiBlasi en operaciones.
- Tampa Commercial Property Management: `info@` y `support@tampacommercialpropertymanagement.com` son malos/no usables.
- Facturación pendiente: hacer invoices para Albert (mudanza, pisos pequeños con Betco y ajustar los invoices), para Wanda (pisos de wax), y revisar si falta otro trabajo por facturar.
- 2026-04-27: Eric activated permanent SEO Commander weekly execution mode for Cronos until stopped. Protocol: `marketing/seo-local/SEO_COMMANDER_WEEKLY_PROTOCOL.md`. Weekly rhythm for Tim Cook: Mon technical, Tue money pages, Wed geo, Thu GBP/reputation, Fri authority/links, Sat CRO, Sun war room, plus daily 23:00 Telegram report. Immediate execution published Small Office Cleaning Tampa and Floor Scrubbing Tampa pages, added CTA/trust boxes to six money pages, added internal-link blocks on Services/Tampa pages, and drafted geo pages for Brandon, Riverview, Clearwater, St. Petersburg, Wesley Chapel, and Temple Terrace.
