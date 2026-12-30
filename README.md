# conectaPeru

**Brechas de cobertura móvil 4G, infraestructura de antenas y estrategias de expansión multioperadora (Claro, Bitel, Movistar y Entel) en el Perú**  
Proyecto de fin de semestre · Análisis de Datos Geoespaciales · QGIS 4.4.0 · 29 de diciembre de 2026

[Proyecto QGIS Autónomo (`conectaPeru.qgz`)](conectaPeru.qgz) · [Informe PDF (APA 7)](informe/conectaPeru.pdf) · [Informe Word (APA 7)](informe/conectaPeru.docx) · [Visor de Tableros](visor.html)

![Mapa Maestro de Acción y Hoja de Ruta Nacional](mapas/12_resumen_ejecutivo_accion.png)

## Resumen del Estudio

Se evaluaron **108.139 centros poblados** del Perú en 25 departamentos (incluido Callao), 196 provincias y 1.892 distritos, integrando la cobertura móvil oficial de OSIPTEL (edición 2026-III), el registro histórico de **58.689 estaciones base (antenas)**, estimaciones poblacionales WorldPop 2024 y un modelo de relieve topográfico 3D continuo. Todas las razones sociales fueron unificadas a sus marcas comerciales (**Claro, Bitel, Movistar y Entel**).

- **Brecha 4G garantizada:** **94.998 centros poblados (87,85 %)** bajo el umbral del 50 %, con una diferencia rural-urbana de **48,12 puntos porcentuales**.
- **Demanda prioritaria:** **17.528 localidades** en celdas con ≥ 100 habitantes estimados (**2,96 millones de habitantes** en 11.926 celdas únicas).
- **Palancas rápidas sobre infraestructura existente:** **57.497 centros con señal oculta aprovechable** (cobertura ampliada ≥ 50 %) y **11.784 localidades con torres 2G/3G** listas para migrar a 4G.
- **Zonas de expansión y exclusión crítica:** **65 zonas verdes circulares** (669 mil hab. alcanzables), **38 zonas rojas críticas** (1.711 centros sin señal garantizada ni ampliada) y **227 distritos sin 4G**.

## Estructura del Repositorio

```text
conectaPeru/
├── conectaPeru.qgz     # Proyecto QGIS 4.4 autónomo (51 capas, 12 temas, 12 diseños)
├── mapas/              # 12 tableros cartográficos ejecutivos exportados de QGIS (240 DPI)
├── informe/            # Informe académico APA 7 (Times New Roman 12 pt) en PDF y Word
├── datos/              # Bases CSV limpias y normalizadas (analisis.csv e historico.csv)
├── tablas/             # 11 tablas resumen CSV listas para consulta en Excel
├── visor.html          # Explorador ligero de los 12 tableros QGIS y consulta puntual
└── index.html          # Redirección directa al visor
```

## Proyecto QGIS 100 % Autónomo (`conectaPeru.qgz`)

El archivo único [`conectaPeru.qgz`](conectaPeru.qgz) (**22,6 MB**) funciona de forma **completamente independiente**: no requiere carpetas externas porque incrusta internamente su GeoPackage (21 tablas), los 4 rásters de relieve/población y todos los iconos y gráficas vectoriales.

Incluye **51 capas organizadas en 8 grupos**, **12 Temas de Mapa** en un clic y **12 Diseños de Impresión** editables:

1. **01 · Contexto Geográfico y Relieve 3D** (10 capas): relieve 3D continuo sin cortes, alternativa nocturna, sombreado, ríos y lagos recortados al Perú, países vecinos atenuados y 25 capitales departamentales oficiales verificadas.
2. **02 · Diagnóstico de Brecha, Calor y Áreas Rojas** (5 capas): coropleta departamental, mapa de calor, 38 áreas rojas circulares (20 km) y capa nacional de 108.139 centros.
3. **03 · Señal Oculta, Modernización 2G/3G y Demanda** (6 capas): 4G actual (13.141), señal oculta (57.497), sitios 2G/3G (11.784), demanda prioritaria (17.528), ráster WorldPop 2024 y prioridad distrital.
4. **04 · Zonas Verdes Circulares y Conexiones de Red** (7 capas): 65 anillos verdes concéntricos (9 y 18 km), 103 líneas conectoras curvas, 39 corredores troncales y anillos de antenas.
5. **05 · Infraestructura de Antenas y Red 5G** (5 capas): torres de nodos principales y regionales, 620 nodos 5G, mapa de calor de estaciones base y gráficas circulares QGIS por departamento.
6. **06 · Operadoras, Liderazgo Distrital y Competencia** (11 capas): cobertura 4G garantizada y ampliada de Movistar, Claro, Bitel y Entel, operadora líder por distrito y competencia efectiva (2–4 redes).
7. **07 · Ingeniería a Escala Local** (4 capas): 123 micro-enlaces locales y 36 anillos de 2,5 km en Costa (Piura), Sierra (Puno) y Selva (Iquitos).
8. **08 · Mapas Base Online (XYZ Opcionales)** (3 capas): CartoDB Positron, ESRI World Hillshade y ESRI Satelital (requieren internet solo si se activan manualmente).

## 12 Tableros Cartográficos (`mapas/`)

| Lámina | Tablero | Enfoque |
|---|---|---|
| [01](mapas/01_panorama_brecha.png) | **Brecha 4G y Zonas Rojas Críticas** | Tasa departamental térmica, 38 áreas rojas circulares (20 km) y ranking Top 8. |
| [02](mapas/02_calor_demanda_worldpop.png) | **Calor de Brecha y Demanda WorldPop** | Mapa de calor de brecha cruzado con población WorldPop 2024 (2,96 M hab. prioritarios). |
| [03](mapas/03_senal_oculta_modernizacion.png) | **Señal Oculta y Modernización 2G/3G → 4G** | Contraste 4G garantizada actual (13.141) vs señal ampliada (+57.497) y torres 2G/3G (11.784). |
| [04](mapas/04_oportunidades_expansion.png) | **Zonas Verdes Circulares y Conexiones** | Top 65 anillos verdes (9 y 18 km), 103 enlaces geodésicos y 39 corredores nacionales. |
| [05](mapas/05_infraestructura_antenas.png) | **Antenas, Estaciones Base y Red 5G** | Parque de 58.689 estaciones base, anillos 8–12 km, 620 nodos 5G y gráficas por región. |
| [06](mapas/06_comparativa_operadoras.png) | **Comparativa de Cuatro Operadoras** | Movistar, Claro, Bitel y Entel a escala idéntica (4G garantizada vs ampliada). |
| [07](mapas/07_dominio_competencia_distrital.png) | **Dominio Distrital y Competencia 4G** | Líder en 1.874 distritos (Claro 894, Bitel 400, Movistar 358, Entel 13) y 227 distritos sin 4G. |
| [08](mapas/08_oportunidades_cuatro_operadoras.png) | **Oportunidades por Empresa** | Palancas cuantificadas para **Claro, Bitel, Movistar y Entel** sobre 17.528 prioridades. |
| [09](mapas/09_prioridad_distrital.png) | **Prioridad Distrital y Densidad** | Concentración en 1.874 distritos y correlación con densidad (Spearman ρ = −0,610). |
| [10](mapas/10_macroregiones_norte_amazonia.png) | **Macro-Regiones: Norte vs Amazonía** | Contraste entre Macro Norte (6.562 prioritarios) y Macro Amazonía (91,4 % brecha). |
| [11](mapas/11_zoom_local_regiones.png) | **Ingeniería Local (Costa, Sierra y Selva)** | Detalle a 2,5 km en Piura, Puno (Lago Titicaca) e Iquitos (Río Amazonas). |
| [12](mapas/12_resumen_ejecutivo_accion.png) | **Mapa Maestro y Hoja de Ruta País** | Síntesis multioperadora y plan nacional recomendado en cuatro fases (24 meses). |

## Datos CSV Normalizados (`datos/` y `tablas/`)

Todos los archivos CSV están codificados en UTF-8 con nombres comerciales unificados (**Claro, Bitel, Movistar y Entel**):

- **[`datos/analisis.csv`](datos/analisis.csv)** (108.139 filas): base maestra de centros poblados (OSIPTEL 2026-III) con cobertura 2G–5G garantizada y ampliada, población WorldPop, brecha 4G, señal oculta, sitios 2G/3G, macro-región y palanca de acción.
- **[`datos/historico.csv`](datos/historico.csv)** (51.366 filas): registro de estaciones base (antenas) 2G–5G por operadora y centro poblado (OSIPTEL 2023-03).
- **[`tablas/`](tablas/)**: 11 resúmenes listos para consulta en Excel ([`oportunidades_operadoras.csv`](tablas/oportunidades_operadoras.csv), [`operadoras.csv`](tablas/operadoras.csv), [`antenas_operadoras.csv`](tablas/antenas_operadoras.csv), [`macroregiones.csv`](tablas/macroregiones.csv), [`departamentos.csv`](tablas/departamentos.csv), [`provincias.csv`](tablas/provincias.csv), [`distritos.csv`](tablas/distritos.csv), [`ambito.csv`](tablas/ambito.csv), [`clusters_oportunidad.csv`](tablas/clusters_oportunidad.csv), [`clusters_alerta_roja.csv`](tablas/clusters_alerta_roja.csv) y [`densidad.csv`](tablas/densidad.csv)).

## Fuentes Oficiales

| Entidad | Recurso | Uso |
|---|---|---|
| **OSIPTEL (2026)** | [Listado de centros poblados con cobertura 2026-III](https://www.gob.pe/i/5683634) | Cobertura móvil declarada 2G–5G (108.139 centros; *Integratel* normalizada a **Movistar**). |
| **OSIPTEL (2023)** | [Cobertura de servicio móvil por empresa operadora](https://catalogo.datosabiertos.gob.pe/dataset/cobertura-de-servicio-movil-por-empresa-operadora) | Registro de 58.689 estaciones base (*Telefónica*, *América Móvil* y *Viettel* normalizadas a marcas comerciales). |
| **WorldPop (2025)** | [Constrained Population 2024 Peru — R2025A v1](https://doi.org/10.5258/SOTON/WP00839) | Estimaciones poblacionales de 100 m agregadas a celdas de 0,01° (~1 km). |
| **Osinergmin** | [Servicio de límite distrital](https://gisem.osinergmin.gob.pe/serverch/rest/services/Cartografia/LIMITE_DISTRITAL/MapServer/0) | Cartografía de 1.874 polígonos distritales en WGS 84. |
| **AWS / Natural Earth** | [Terrain Tiles DEM](https://registry.opendata.aws/terrain-tiles/) y [Natural Earth](https://www.naturalearthdata.com/) | Relieve topográfico 3D continuo del Perú, red hidrográfica recortada y Lago Titicaca. |

*Software SIG empleado: **QGIS 4.4.0-Auckland** · Sistema de referencia: **WGS 84 (EPSG:4326)**.*
