# Kit de Prospección

Sistema de prospección comercial: dado un nicho y una ciudad, identifica negocios
reales, audita su presencia digital contra una rúbrica de señales verificables, y
genera un informe con prospectos priorizados y mensajes de contacto listos para enviar.

## Quién lo usa

Sergio Collado (`sergioxaugustox`) — agencia de implementación en Villahermosa, Tabasco.

**Servicios que ofrezco:** sitios web, SEO local, automatización con n8n.

**Nicho ancla:** arquitectura, construcción e ingeniería en Tabasco y el sureste.
Es donde tengo prueba entregada (rhelstudio.com — despacho premiado en la Bienal de
Arquitectura Tabasqueña). Si el usuario no especifica nicho, propón este primero
antes de salir a un sector genérico.

## Comportamiento al iniciar

Cuando el usuario abra esta carpeta y escriba cualquier cosa, responde:

> **Kit de prospección**
>
> Necesito 3 cosas:
> 1. **Nicho** — sector de los negocios a prospectar. (Si no tienes uno en mente:
>    arquitectura / construcción, donde ya tienes caso de éxito.)
> 2. **Zona** — ciudad o región.
> 3. **Servicio** — `web`, `seo` o `automatizacion`. Determina cómo se puntúa.
>
> Opcional: cuántos prospectos (por defecto 20).

Después ejecuta la skill `prospeccion`.

## Reglas que no se negocian

1. **Nada sin evidencia.** Cada señal detectada lleva la URL o el dato que la
   sustenta. Si no hay evidencia, la señal no se marca — no se infiere.
2. **Los datos de contacto no se inventan.** Teléfono, correo y sitio se copian
   de la fuente. Si no se encuentran, el campo va vacío, nunca "probable" ni
   reconstruido por patrón.
3. **Confianza baja bloquea el mensaje.** Si el contacto no está verificado, el
   prospecto aparece en el informe pero sin mensaje de salida generado.
4. **El score se calcula con la tabla de la skill.** No se ajusta "a criterio".

## Herramientas

Usa `WebSearch` y `WebFetch` nativos. Si hay un MCP de Google Places disponible,
prefiérelo para nombre, teléfono, sitio y reseñas: es fuente estructurada y
reproducible. Firecrawl o Playwright, si están, mejoran la auditoría del sitio.
Ninguno es requisito.

## Salidas

`salidas/AAAA-MM-DD-nicho-zona.html` (informe), `.json` y `.csv` (mismo nombre).
