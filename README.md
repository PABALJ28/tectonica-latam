# Cartografía Tectónica de Apoyo · América Latina y el Caribe

Repositorio cartográfico y visor web interactivo para la consulta, correlación y análisis regional de la arquitectura tectónica de América Latina y el Caribe. La compilación integra mapas tectónicos de referencia a escala continental —desde México y la región circuncaribe hasta el extremo austral de Sudamérica— servidos como teselas ráster estáticas en formato estándar **XYZ** para su visualización en navegador y consumo directo en entornos SIG de escritorio (QGIS / ArcGIS).

> **Visor web interactivo:** https://pabalj28.github.io/tectonica-latam/

---

## Cobertura regional y referencias cartográficas

La compilación articula tres marcos geodinámicos regionales concebidos como insumo cartográfico de apoyo para el análisis de dominios tectónicos, sistemas estructurales y contextos metalogenéticos:

1. **México**
   - Dominios tectónicos continentales, corteza oceánica del Pacífico y del Golfo de México, sistemas de fallas, pliegues y lineamientos estructurales.
   - **Referencia:** Padilla y Sánchez, R. J., Domínguez Trejo, I., López Azcárraga, A. G., Mota Nieto, J., Fuentes Menes, A. O., Rosique Naranjo, F., Germán Castelán, E. A., & Campos Arriola, S. E. (2013). *Tectonic Map of Mexico 2013*. División de Ingeniería en Ciencias de la Tierra, Facultad de Ingeniería, Universidad Nacional Autónoma de México (UNAM).

2. **América Central y el Caribe**
   - Integración de estructuras continentales y *offshore*, plataforma continental, edad del fondo oceánico y unidades metalogenéticas regionales.
   - **Referencia:** Bouysse, P. et al. (2021). *Mapa Tectónico de América Central y el Caribe / Tectonic Map of the Caribbean*. Commission for the Geological Map of the World (CGMW / CCGM).

3. **Sudamérica**
   - Unidades, provincias y ambientes tectónicos cratónicos, móviles y andinos a escala sudamericana.
   - **Referencia:** Cordani, U. G., Ramos, V. A., Fraga, L. M., Cegarra, M., Delgado, I., Souza, K. G. de, Gomes, F. E. M., & Schobbenhaus, C. (2016). *Tectonic Map of South America / Mapa Tectónico de América del Sur* (2.ª ed., escala 1:5,000,000). Commission for the Geological Map of the World (CGMW), Servicio Geológico de Brasil (CPRM/SGB) y Servicio Geológico Minero Argentino (SEGEMAR).

---

## Especificaciones técnicas y geodésicas

| Parámetro | Especificación |
| :--- | :--- |
| **Sistema de referencia de origen** | WGS 84 (`EPSG:4326`) |
| **Proyección de despliegue web** | WGS 84 / Pseudo-Mercator (`EPSG:3857`) |
| **Formato de distribución** | Teselas ráster PNG con canal alfa en esquema estándar `{z}/{x}/{y}` |
| **Niveles de detalle (Zoom)** | `Z2` – `Z7` (escala continental a regional) |
| **Cliente web** | Leaflet con selector de mapas base (claro, relieve sombreado, oscuro), control independiente de opacidad y enfoque por región |
| **Interoperabilidad SIG** | Consumo directo vía **XYZ Tiles** en QGIS, ArcGIS Pro y clientes web estándar sin dependencia de servidor dinámico |

---

## Consumo directo en QGIS (XYZ Tiles)

Para cargar cualquier región como capa cartográfica de apoyo sin descargar archivos locales:

1. En el panel **Navegador** de QGIS, hacer clic derecho sobre **XYZ Tiles** > **Conexión nueva...**
2. Asignar un nombre descriptivo, configurar el **Nivel mínimo de zoom** en `2` y el **Nivel máximo de zoom** en `7`, y pegar la URL correspondiente:

- **México:** `https://pabalj28.github.io/tectonica-latam/tiles/mexico/{z}/{x}/{y}.png`
- **América Central y Caribe:** `https://pabalj28.github.io/tectonica-latam/tiles/caribe/{z}/{x}/{y}.png`
- **Sudamérica:** `https://pabalj28.github.io/tectonica-latam/tiles/sudamerica/{z}/{x}/{y}.png`

*(Cada enlace también puede copiarse directamente con el botón **Copiar URL XYZ (QGIS)** dentro del visor web).*

---

## Alcance y limitaciones de uso

Esta compilación tiene carácter estrictamente técnico-científico y de consulta regional. Las geometrías y límites entre unidades responden a escalas continentales y a procesos de georreferenciación y teselado para visualización web, por lo que no sustituyen la cartografía geológica oficial de detalle ni los levantamientos de campo a escala local. Los derechos intelectuales de las obras cartográficas primarias pertenecen íntegramente a sus respectivos autores e instituciones compiladoras.
