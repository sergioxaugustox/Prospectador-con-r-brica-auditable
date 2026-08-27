---
name: prospeccion
description: Prospección comercial con auditoría de presencia digital. Úsala cuando el usuario pida buscar clientes potenciales, prospectar un nicho, encontrar negocios que necesiten web/SEO/automatización, o analizar la presencia digital de una lista de empresas. También cuando entregue URLs sueltas para evaluar como prospectos.
---

# Prospección con rúbrica

Convierte "búscame clientes" en una lista priorizada y defendible.

## Entradas

| Campo | Requerido | Por defecto |
|---|---|---|
| `nicho` | sí | — |
| `zona` | sí | — |
| `servicio` | sí | uno de: `web`, `seo`, `automatizacion` |
| `cantidad` | no | 20 |

Si falta alguno de los tres primeros, pregúntalo. No asumas.

## Paso 1 — Descubrimiento

Busca negocios reales del nicho en la zona. Fuentes, en orden de preferencia:

1. MCP de Google Places, si está disponible (`search_nearby` + `get_place_details`).
2. `WebSearch` con consultas variadas: directorios locales, cámaras y colegios
   profesionales, resultados de premios o concursos del sector, redes sociales.

Por cada negocio registra: `nombre`, `sitio_web`, `telefono`, `correo`,
`direccion`, `resenas_total`, `calificacion`, `fuente_url`.

**Campo vacío es un resultado válido.** No completes por inferencia. No construyas
correos con patrones (`contacto@dominio`) salvo que aparezcan escritos en el sitio.

Descarta cadenas nacionales y franquicias: no compran local.

## Paso 2 — Auditoría

Para cada negocio con sitio web, haz `WebFetch` y evalúa las señales. Para los que
no tienen sitio, evalúa solo las señales que no lo requieren.

Cada señal se marca **solo** con evidencia: la URL revisada, el fragmento observado
o el dato de la API. Sin evidencia, la señal queda en `null` (no evaluada), que no
es lo mismo que `false` (evaluada y ausente).

### Señales y pesos

| # | Señal | Cómo se verifica | web | seo | automatizacion |
|---|---|---|---|---|---|
| 1 | Sin sitio web | Ninguna búsqueda devuelve dominio propio | 40 | 30 | 10 |
| 2 | Sin HTTPS | La URL responde en `http://` o da error de certificado | 15 | 15 | 0 |
| 3 | No responsive | Falta `<meta name="viewport">` o el layout es fijo | 20 | 10 | 0 |
| 4 | Desactualizado | Copyright, última nota o último proyecto de hace 2+ años | 15 | 10 | 5 |
| 5 | Sin título ni meta-description útiles | `<title>` genérico/ausente, sin `meta-description` | 5 | 25 | 0 |
| 6 | Sin ficha de Google Business | No aparece en Places ni en el mapa | 5 | 25 | 5 |
| 7 | Reseñas sin responder | 10+ reseñas, ninguna con respuesta del dueño | 0 | 20 | 30 |
| 8 | Sin formulario ni WhatsApp | Solo teléfono o correo escrito en texto plano | 10 | 5 | 35 |
| 9 | Agenda/cotización solo por teléfono | No hay forma de solicitar en línea | 0 | 0 | 25 |
| 10 | Redes inactivas | Última publicación hace 6+ meses | 5 | 10 | 5 |

Los pesos son deliberadamente distintos por servicio: el mismo negocio puede ser
un prospecto pésimo para web y excelente para automatización. Esa es la razón de
existir de la tabla.

### Cálculo del score

Solo entran al cálculo las señales que se pudieron evaluar (true o false).
Las que quedaron en `null` no cuentan ni arriba ni abajo.

score      = (puntos obtenidos / puntos posibles de las señales evaluadas) x 100
cobertura  = señales evaluadas / 10

Ambos números se reportan siempre juntos. Un score de 100 con cobertura 0.2
significa "todo lo que pude ver apunta a que sí, pero vi poco" — no es lo
mismo que 100 con cobertura 0.9, y el informe no debe dejar que se confundan.

## Paso 3 — Confianza

Por prospecto, calcula `confianza_contacto`:

- **alta** — teléfono o correo obtenidos de Places o del propio sitio, con URL.
- **media** — obtenidos de un directorio de terceros, sin confirmar en el sitio.
- **baja** — no encontrados, o encontrados sin fuente citable.

Y `senales_evaluadas` = cuántas de las 10 pudieron verificarse. Si son menos de 6,
márcalo: el score es parcial y hay que decirlo.

## Paso 4 — Prioridad

### Señal decisiva

Cada servicio tiene una señal que por sí sola justifica el contacto, sin
importar el resto:

| Servicio | Señal decisiva |
|---|---|
| `web` | #1 Sin sitio web |
| `seo` | #6 Sin ficha de Google Business |
| `automatizacion` | #9 Agenda/cotización solo por teléfono |

Si la decisiva es true, el prospecto es **prioridad alta** aunque la cobertura
sea baja. La razón: no es una señal más en la suma, es la premisa de la oferta.

### Prioridad

1. Señal decisiva en true → **alta**
2. score >= 70 y cobertura >= 0.5 → **alta**
3. score >= 45 → **media**
4. resto → **baja**

## Paso 5 — Mensajes

Genera mensaje de contacto solo cuando se cumplan **las dos** condiciones:

- `prioridad` es alta o media
- `confianza_contacto` es alta o media

Confianza baja → el prospecto va en el informe con la nota "contacto sin
verificar", sin mensaje. No se redacta outreach sobre un dato que el sistema
no puede citar.

Cada mensaje sigue esta estructura, en este orden:

1. **Saludo + quién soy** — una línea. "Soy Sergio Collado, hago sitios web
   para despachos de arquitectura aquí en Villahermosa." Primera persona
   singular siempre: trabajo solo, no hay "nosotros".
2. **Lo que observé, en términos de su negocio** — no del hallazgo técnico.
   Un despacho sin sitio no tiene "una carencia digital": tiene obra que
   nadie puede ver y referidos que no saben a dónde ir.
3. **La oferta abre conversación, no cierra venta.** Ofrece un ejemplo hecho
   con la obra del propio despacho. Nada de referencias, portafolio, enlaces
   ni nombres de otros clientes en el primer mensaje. La prueba se entrega
   cuando el prospecto responde, no antes.
4. **Pregunta de sí o no.**

Máximo 90 palabras. Tono de vecino que sabe del tema, no de consultor.

**Prohibido:**
- Enumerar las fuentes donde se buscó (directorios, registros, redes).
  El prospecto no quiere saber cómo se le rastreó.
- Cumplidos con zancadilla ("su trayectoria es grande, pero...").
- Afirmar sobre señales en `null`. Solo se habla de lo verificado.
- Vocabulario de auditoría: presencia digital, punto de conversión,
  oportunidad, optimizar.
- Plural mayestático.

## Paso 6 — Informe

Genera tres archivos en `salidas/` con nombre `AAAA-MM-DD-nicho-zona`:

**`.html`** — autocontenido, sin CDN ni dependencias externas. Contiene:
tabla ordenada por score con badge de prioridad y de confianza; ficha expandible
por prospecto con las 10 señales y su evidencia enlazada; los mensajes en bloques
copiables; y un encabezado con nicho, zona, servicio, fecha, total encontrado y
cuántos quedaron sin contacto verificado.

**`.json`** — los datos crudos, una entrada por prospecto con todas las señales,
evidencias, score y confianza.

**`.csv`** — plano, importable a Airtable o Sheets: `nombre, telefono, correo,
sitio, score, prioridad, confianza, senal_principal, fuente_url`.

## Al terminar

Reporta en una línea: cuántos se encontraron, cuántos de prioridad alta, y cuántos
quedaron sin contacto verificado. Ese último número es el que dice si la corrida
sirve o hay que buscar en otra fuente.
