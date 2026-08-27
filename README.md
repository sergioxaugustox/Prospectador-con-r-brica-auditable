# Prospectador con rúbrica auditable

Sistema de prospección comercial que identifica negocios de un nicho, audita su
presencia digital contra una rúbrica de señales verificables y entrega prospectos
priorizados con evidencia enlazada y mensajes de contacto listos.

Construido sobre Claude Code como skill. Corre en local, sin servidor.

---

## El problema

Prospectar en frío consume horas y produce listas que no se pueden defender. La
salida típica de una herramienta de IA es una lista de negocios con un "score de
oportunidad" que nadie puede auditar: no se sabe de dónde salió el teléfono, ni
por qué ese prospecto está arriba del otro, ni qué se verificó y qué se supuso.

Eso tiene un costo real: si el dato de contacto está mal o el diagnóstico es
falso, el mensaje de acercamiento quema al prospecto. En un mercado local y
pequeño —despachos de arquitectura en Villahermosa, Tabasco— quemar cuatro
prospectos es quemar el gremio.

El requisito, entonces, no era "encontrar clientes". Era **que cada afirmación
del sistema tuviera respaldo citable, y que el sistema se callara cuando no lo
tuviera.**

---

## Fuentes / Entradas

**Entrada:** nicho, zona y servicio (`web`, `seo` o `automatizacion`).

**Fuentes de descubrimiento:** búsqueda web, directorios locales, colegios y
registros profesionales, redes sociales. Diseñado para preferir un MCP de Google
Places cuando esté disponible; la corrida documentada aquí se hizo sin él.

**Salida:** informe HTML autocontenido, más `.json` y `.csv` para CRM.

---

## Arquitectura

```
nicho + zona + servicio
  → descubrimiento (búsqueda web / directorios / Places si hay MCP)
  → auditoría por prospecto (10 señales, cada una con evidencia o null)
  → score sobre lo evaluado + cobertura + señal decisiva
  → confianza de contacto (alta / media / baja)
  → mensajes SOLO si prioridad y confianza lo permiten
  → informe HTML + JSON + CSV
```

---

## Ingeniería

Las tres decisiones que definen el sistema, y los dos errores que costó llegar
a ellas.

### 1. `null` no es `false`

Una señal no evaluada y una señal evaluada-y-ausente son cosas distintas. "No
pude comprobar si tiene ficha de Google Business" no es "no tiene ficha".

El sistema distingue ambos estados explícitamente y muestra la razón en el
informe. Cada señal marcada como presente lleva la URL o el fragmento que la
sustenta. Sin evidencia, la señal queda en `null` — nunca se infiere.

### 2. El error de normalización

**Primera versión:** el score se normalizaba sobre los 115 puntos posibles de
las 10 señales, aunque solo se hubieran podido evaluar dos.

Consecuencia: un despacho **sin sitio web** —el prospecto ideal para una oferta
de web— sacaba 40/115 = 35% y caía en prioridad baja. La primera corrida real
devolvió **0 prospectos de prioridad alta sobre 15**. La herramienta reportaba
cero oportunidades en un nicho lleno de ellas.

El fallo no era de datos ni de modelo: era aritmético. **El sistema penalizaba
la ausencia de evidencia como si fuera evidencia negativa.**

**Corrección:**

```
score     = puntos obtenidos / puntos posibles de las señales EVALUADAS x 100
cobertura = señales evaluadas / 10
```

Ambos se reportan siempre juntos. Un score de 100 con cobertura 0.2 significa
"todo lo que pude ver apunta en la misma dirección, pero vi poco" — y el informe
no permite confundirlo con una auditoría completa.

Se agregó además el concepto de **señal decisiva**: por servicio, una señal que
por sí sola justifica el contacto sin importar la cobertura (para `web`, no tener
sitio; para `seo`, no tener ficha de Google Business; para `automatizacion`,
agendar solo por teléfono). No es una señal más en la suma: es la premisa de la
oferta.

**Resultado del cambio:** mismos datos de entrada, misma corrida, de 0 a 12
prospectos accionables. Sin tocar una sola fuente.

### 3. Confianza baja bloquea el mensaje

El sistema clasifica la confianza del dato de contacto en alta / media / baja
según su procedencia. Con confianza baja, el prospecto aparece en el informe
marcado como "contacto sin verificar" **y no se le redacta mensaje**.

En la corrida documentada, 4 de 12 prospectos de prioridad alta quedaron sin
mensaje por esta regla. El sistema se niega a redactar outreach sobre un dato
que no puede citar.

Los mensajes tampoco pueden afirmar nada sobre señales en `null`: solo se habla
de lo verificado.

### 4. Validación manual: 33% de falsos positivos

El sistema reportó **12 de 15** despachos sin sitio web propio. Verifiqué los 15
a mano.

**Resultado real: 8 sin sitio, 7 con sitio.** Cuatro falsos positivos, todos en
la señal decisiva — la que dispara prioridad alta.

Causa probable: el descubrimiento depende de que el dominio se parezca al nombre
del despacho. Varios estudios pequeños enlazan su sitio únicamente desde la bio
de Instagram o el campo "sitio web" de Facebook, con dominios que no coinciden
con la razón social. La búsqueda por nombre no los cruza.

**Corrección pendiente** (diseñada, no implementada): la señal decisiva no se
marca `true` con una sola búsqueda fallida. Requiere tres verificaciones
negativas registradas como evidencia — nombre exacto entre comillas, enlace en
bio de redes, y dominio probable. Si alguna no se pudo ejecutar, la señal queda
en `null`, no en `true`.

Es el mismo error de la sección 2, un nivel más abajo: ausencia de evidencia
tratada como evidencia de ausencia.

---

## Stack

- Claude Code (skill en `.claude/skills/`) — orquestación y auditoría
- `WebSearch` / `WebFetch` nativos — descubrimiento y análisis de sitios
- HTML autocontenido, sin dependencias ni CDN — informe
- JSON y CSV — exportación a CRM

Sin servidor, sin base de datos, sin API de pago. Corre en local.

---

## Mi rol

Diseño completo: la rúbrica de señales y sus pesos por servicio, el modelo de
scoring, las reglas de evidencia y confianza, las restricciones de redacción de
los mensajes, y el formato del informe. Implementación, corrida y validación
manual de los resultados.

---

## Resultado

Corrida documentada: **despachos de arquitectura en Villahermosa, Tabasco**,
servicio `web`, 15 prospectos.

| | v1 | v2 |
|---|---|---|
| Prioridad alta | 0 | 12 |
| Mensajes generados | 0 | 8 |
| Sin contacto verificado | 4 | 4 |

Validación manual sobre los 15: **8 sin sitio web confirmados, 7 con sitio.**
El sistema acertó en 8 de 12 de sus prioridades altas.

Cobertura de señales en esta corrida: 0.1–0.2. Baja, y declarada como tal en el
informe. Sin MCP de Google Places, tres de las diez señales no son verificables
—`WebFetch` no renderiza Google Maps— y el informe lo dice en su nota
metodológica en lugar de rellenar los huecos.

---

## Limitaciones conocidas

- La señal decisiva tiene ~33% de falsos positivos con verificación simple.
  Corrección diseñada, pendiente de implementar.
- Sin MCP de Google Places, las señales #6, #7 y #10 quedan sin evaluar.
- Los datos de contacto no se garantizan vigentes; el sistema declara su
  confianza y la verificación final es manual.
- Los pesos de la rúbrica son un punto de partida basado en criterio propio,
  no en datos de conversión. Se ajustan con resultados reales.

---

## Uso

```
nicho + zona + servicio → informe en salidas/AAAA-MM-DD-nicho-zona.html
```

Ver `INSTRUCCIONES.md`. La rúbrica completa está en
`.claude/skills/prospeccion/SKILL.md`.

---

## Enlaces

- Informe de ejemplo: `salidas/2026-08-26-arquitectura-villahermosa.html`
- Autor: [sergioxaugustox](https://github.com/sergioxaugustox)
