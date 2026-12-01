# Trayectorias de Transformación — Guapi (Pacífico Colombiano)

Plataforma analítica interactiva del proyecto **Hermes 68094** (*Trayectorias de transformación para la pesca artesanal y agricultura en el Pacífico colombiano a partir del caso de Guapi, Cauca*) y de la **Práctica Académica Especial (PAE)** enfocada en dinámicas de mercado, inversiones y finanzas para la transición socio-tecno-ecológica.

## Estructura del Repositorio Público

- **`index.html`**: Aplicación web interactiva autocontenida (compatible con escritorio, dispositivos móviles, modo claro/oscuro y GitHub Pages) con **`178` actores humanos y colectivos (`A-01`–`A-178`)**, **`120` actores no humanos (`NH-01`–`NH-120`)** —diferenciados teóricamente entre **NH Ecológicos SSTE** (*Andersson et al., 2024*), **Materiales y Tecnología** (*Geels/TIP*) y **Reglas** (*Geels, 2004*: regulativas, normativas y cognitivas)— y **`108` relaciones documentadas**.
- **`Compartido - Trayectorias de transformación para la pesca artesanal y agricultura/`**: Repositorio público de fuentes secundarias, fichas de estudio, literatura teórica, matrices consolidadas e informes vinculados directamente desde `index.html`.
  - `INFORMACIÓN SECUNDARIA TRAYECTORIAS DE TRANSFORMACION/`: Corpus documental (`121` fuentes locales en `.pdf` y `.html`).
  - `Presentaciones y fichas de sesiones de estudio/`: Fichas bibliográficas y empíricas del equipo.
  - `Referencias para estudiar/`: Literatura base (*Geels 2004*, *Kanger & Schot 2019*, *Andersson et al. 2024*, *Boni et al. 2023*).
  - `Análisis de actores.xlsx` / `Propuesta Salomé_AUDITADO.xlsx` / `Informe_Actores_Nuevos_Aaron.docx`.

## Módulos Interactivos de `index.html`

1. **Mapa Pentagonal (SSTE)**
   - Implementa el *Pentagonal Map for System Analysis* (*TIP Resource Lab*) sobre las cinco dimensiones sociotécnicas (*Ciencia, Tecnología e Infraestructura*; *Políticas y Gobernanza*; *Inversiones y Finanzas*; *Mercados y Usuarios*; *Sociedad y Cultura*) y la tipología institucional de reglas de **Geels (2004)** (*regulativas, normativas y cognitivas*).
   - Incluye navegación por **arrastre y zoom al cursor/táctil**, vista **Grafo SSTE (`A ↔ NH`)**, ventana flotable **"Versión expandida/detallada"** (anillos concéntricos *Sistema*, *Actores*, *Materiales/NH Ecológicos* y *Reglas* en 5 sectores radiales sin superposición de texto, con zoom y arrastre de ventana y contenido), análisis detallado en 3 bloques al seleccionar líneas interdimensionales, hipervínculos internos y fichas modales con enlace directo a las fuentes `.pdf` y `.html`.

2. **Comparativo Inteligente — Mapa de Gotas**
   - Herramienta comparativa de elaboración propia para contrastar **2 o 3 elementos o dimensiones** separados por punto y coma (`;`).
   - Ubica cada seminúcleo en su dimensión principal (con advertencia automática si comparten dimensión), sitúa los elementos comparados en el primer nivel gravitatorio, calcula convergencias simétricas (triple y por pares), permite crear **conexiones manuales interactivas** y abre comparativos modales con acceso directo a las fuentes.

3. **Georreferenciación — Mapa de Guapi**
   - Cartografía real interactiva con **Leaflet.js** centrada en Guapi, Cauca (`2.5703, -77.8854`) con 3 mapas base HTTPS (*CartoDB Voyager*, *Esri Satelital* y *CartoDB Dark Matter*), cargador de capas oficiales **GeoJSON** y **WMS**, gestión de `298` registros (`182` con ubicación tentativa preasignada y `116` disponibles para ubicación manual) y cálculo dinámico de **distancia tentativa (Haversine)** y **forma de transporte** (*Terrestre*, *Acuática* o *Aérea/Multimodal*).
