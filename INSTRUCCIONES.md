# Cómo usar este kit

## Requisitos

- Visual Studio Code
- Extensión Claude Code

No hay dependencias que instalar. El kit funciona con las herramientas nativas de
Claude Code (`WebSearch`, `WebFetch`). Si tienes un MCP de Google Places
configurado, la skill lo usará automáticamente y los datos de contacto salen más
confiables.

## Uso

1. Abre esta carpeta en VS Code y arranca Claude Code.
2. Pide la prospección indicando **nicho, zona y servicio**:

   > Prospecta despachos de arquitectura en Villahermosa para `web`
   >
   > Busca constructoras en Tabasco y el sureste para `automatizacion`
   >
   > Analiza estos negocios para `seo`: [urls]

   El servicio importa: cambia los pesos de la rúbrica y por tanto el orden de los
   prospectos. El mismo negocio puede salir #1 para automatización y #14 para web.

3. Revisa el HTML que se genera en `salidas/`.

## Qué esperar del informe

- Tabla priorizada por score, con badge de prioridad y de confianza del contacto.
- Por prospecto: las 10 señales evaluadas, cada una con su evidencia enlazada.
- Mensajes de contacto listos, **solo** para prospectos con contacto verificado.
- `.json` y `.csv` con los mismos datos, para Airtable o Sheets.

## Lo que este kit NO hace

- No garantiza que los datos de contacto estén vigentes. Marca su confianza; la
  verificación final es tuya.
- No manda mensajes. Los redacta.
- No inventa métricas de negocio (facturación, número de empleados). Solo reporta
  lo que pudo observar y de dónde lo sacó.

## Estructura

```
kit-prospeccion/
├── CLAUDE.md                        <- contexto y reglas; Claude lo lee solo
├── INSTRUCCIONES.md                 <- este archivo
├── salidas/                         <- informes generados
└── .claude/
    └── skills/
        └── prospeccion/
            └── SKILL.md             <- la rúbrica y el procedimiento
```
