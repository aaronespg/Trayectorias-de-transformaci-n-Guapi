# Plataforma de Análisis Socio-Tecno-Ecológico y Territorial de Guapi, Cauca

Aplicación analítica interactiva del proyecto **Hermes 68094** (*Trayectorias de transformación para la pesca artesanal y agricultura en el Pacífico colombiano a partir del caso de Guapi, Cauca*) y de la **Práctica Académica Especial (PAE)** enfocada en dinámicas de mercado, inversiones y finanzas para la transición socio-tecno-ecológica.

## Estructura del Repositorio Público

- **`index.html`** (sincronizado con `Compartido - .../Mapa_Pentagonal_Guapi.html`): Aplicación web interactiva autocontenida (compatible con escritorio, dispositivos móviles, modo claro/oscuro y GitHub Pages) con **`178` actores humanos y colectivos (`A-01`–`A-178`)**, **`120` actores no humanos (`NH-01`–`NH-120`)** —diferenciados teóricamente entre **NH Ecológicos SSTE** (*Andersson et al., 2024*), **Materiales y Tecnología** (*Geels/TIP*) y **Reglas** (*Geels, 2004*: regulativas, normativas y cognitivas)— y **`108` relaciones documentadas**.
- **Súper Filtro General SSTE en el encabezado (`Todos` · `Pesca Artesanal` · `Agricultura`):** Control segmentado indexado en tiempo constante (`O(1)` vía `SSTE_SYSTEM_MAP` auditado sobre los `298` registros: `82` exclusivos de **Pesca Artesanal**, `55` exclusivos de **Agricultura** y `161` **Transversales / Ambos**) que sincroniza en vivo los KPIs del encabezado y las 3 pestañas.
- **`Compartido - Trayectorias de transformación para la pesca artesanal y agricultura/`**: Repositorio público de fuentes secundarias, fichas de estudio, literatura teórica, matrices consolidadas e informes vinculados directamente desde `index.html` (`116` PDFs, `60` HTMLs y `130` URLs/videos extraídos de `Propuesta Salomé_AUDITADO.xlsx` con apertura directa en nueva pestaña).
  - `INFORMACIÓN SECUNDARIA TRAYECTORIAS DE TRANSFORMACION/` y `Documentos Normativos - Aaron/`: Corpus documental en `.pdf` y `.html`.
  - `Presentaciones y fichas de sesiones de estudio/`: Fichas bibliográficas y empíricas del equipo.
  - `Referencias para estudiar/`: Literatura base (*Geels 2004*, *Kanger & Schot 2019*, *Andersson et al. 2024*, *Boni et al. 2023*).
  - `Análisis de actores.xlsx` / `Propuesta Salomé_AUDITADO.xlsx` / `Informe_Actores_Nuevos_Aaron.docx`.

## Módulos Interactivos de `index.html`

1. **Mapa Pentagonal (SSTE)**
   - Implementa el *Pentagonal Map for System Analysis* (*TIP Resource Lab*) sobre las cinco dimensiones sociotécnicas (*Ciencia, Tecnología e Infraestructura*; *Políticas y Gobernanza*; *Inversiones y Finanzas*; *Mercados y Usuarios*; *Sociedad y Cultura*) y la tipología institucional de reglas de **Geels (2004)** (*regulativas, normativas y cognitivas*).
   - Incluye navegación por **arrastre y zoom al cursor/táctil**, vista **Grafo SSTE (`A ↔ NH`)**, ventana flotable **"Versión expandida/detallada"** (anillos concéntricos *Sistema*, *Actores*, *Materiales/NH Ecológicos* y *Reglas* en 5 sectores radiales sin superposición de texto, tarjetas ampliadas al pasar el cursor, zoom y arrastre de ventana y contenido), análisis detallado en 3 bloques al seleccionar líneas interdimensionales y fichas modales con enlace directo a fuentes `.pdf`, `.html`, videos y URLs verificadas.

2. **Comparativo Inteligente — Mapa de Gotas**
   - Herramienta comparativa de elaboración propia para contrastar **2 o 3 elementos o dimensiones** separados por punto y coma (`;`), sincronizada con el Súper Filtro General SSTE.
   - Ubica cada seminúcleo en su dimensión principal (con advertencia automática si comparten dimensión), sitúa los elementos comparados en el primer nivel gravitatorio, calcula convergencias simétricas (triple y por pares), permite crear **conexiones manuales interactivas** y abre comparativos modales con acceso directo a las fuentes.

3. **Georreferenciación — Mapa de Guapi**
   - Cartografía real interactiva con **Leaflet.js** centrada en Guapi, Cauca (`2.5703, -77.8854`) con 4 mapas base HTTPS sin clave API (*OpenStreetMap*, *Esri Topo*, *Esri Satelital* y *OSM Nocturno*), cargador de capas oficiales **GeoJSON** y **WMS**, auditoría territorial completa de los `298` registros (`47` en **Guapi Urbano**, `49` en **Guapi Rural / Cuencas y PNN Gorgona**, `113` en **Sedes Externas** regionales/nacionales/Ecuador/internacionales y `89` **Sin ubicación predeterminada**), filtro de alcance territorial, pane SVG dedicado (`connectionsPane`, `zIndex: 650`) con curvas Bézier visibles y nodo central (`zIndexOffset: 1000`), y cálculo dinámico de **distancia tentativa (Haversine)** y **forma de transporte** (*Terrestre*, *Acuática* o *Aérea/Multimodal*).
