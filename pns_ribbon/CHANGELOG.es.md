# Registro de cambios

Qué cambia para quien usa este módulo, una sección por versión publicada, la más reciente primero. El encabezado es la etiqueta de git. Traducción de `CHANGELOG.md`; si difieren, manda el inglés.

## owl1-1.0.18_owl2-1.0.18_owl3-1.0.18 (2026-11-12)

- Odoo 16: el selector de colores y el historial de la banda vuelven a cargar; ahí faltaban sus plantillas de pantalla.
- Página de Apps y README: cada versión de Odoo enlaza a su rama en GitHub, y la portada de la tienda se lee mejor en la cuadrícula.

## owl1-1.0.17_owl2-1.0.17_owl3-1.0.17 (2026-11-09)

- Los banners (tienda de Apps, README y web) muestran las siete series soportadas, de 14.0 a 20.0; los antiguos aún decían 14 y 19. Solo imágenes.

## owl1-1.0.16_owl2-1.0.16_owl3-1.0.16 (2026-11-09)

- Odoo 15, 16, 17, 18 y 20 se suman a 14 y 19: todas las series de 14.0 a 20.0 están probadas y tienen su propia rama plana.
- En Odoo 20 el módulo necesita también `pns_base`, que devuelve el fichero de permisos de acceso y el `get_param` que Odoo 20 quitó. De la 14 a la 19 sigue dependiendo solo de `web`.

## owl1-1.0.12_owl2-1.0.12 (2026-11-04)

- Página de la tienda: una miniatura nueva en 2:1, para que el listado de Odoo Apps ya no recorte los lados del banner.

## owl1-1.0.11_owl2-1.0.11 (2026-11-03)

- Página de la tienda y README: el banner muestra la banda en la esquina superior izquierda, donde la dibuja Odoo.

## owl1-1.0.10_owl2-1.0.10 (2026-11-03)

- Página de la tienda y README: un banner nuevo con una ventana de Odoo de ejemplo que lleva la banda.

## owl1-1.0.9_owl2-1.0.9 (2026-11-01)

- Primera versión pública. Una banda diagonal en la esquina del backend, para que una base de pruebas no se confunda con producción. Se configura en Ajustes → Técnico → PNS Ribbon: texto con `{dbname}`, `{user}` y `{company}`, colores y los últimos 20 pares de colores.
- La banda es un script sencillo, fuera del empaquetador de assets, y aparece en cuanto la página está lista. Probado en Odoo 14.0 y 19.0; de 15.0 a 18.0, próximamente; 13.0 y anteriores, sin soporte.
- Seguridad: el texto de la banda es texto plano (solo se conservan los saltos de línea), y solo los administradores de Ajustes pueden abrir o guardar la configuración.
- Página de la tienda: una tarjeta de código fuente con el repositorio de GitHub y las ramas instalables.

## Antes de la primera versión pública

- 1.0.8 (2026-11-01): 35 tests de Odoo (lectura de colores, booleanos, hex a rgba, claves del historial) eran clases `unittest` normales, que el lanzador de tests de Odoo se salta. Ahora son `TransactionCase`.
- 1.0.3 (2026-10-31): el menú técnico pasa a llamarse *PNS Ribbon*; icono nuevo del módulo; la página de Apps es la local `static/description/index.html`; tests unitarios que no necesitan base de datos de Odoo (`unit_tests/`).
- 1.0.0 (2025-12-01): banda diagonal en la esquina con texto, colores y opacidad configurables; asistente de configuración (solo administradores) con selector de colores, deslizador de opacidad y vista previa en vivo; historial de los últimos 20 pares de colores; variables `{dbname}`, `{db_name}`, `{user}`, `{company}`; interruptor de encendido (`pns_ribbon.enabled`) y de sombra (`pns_ribbon.shadow`); pila OWL1 (Odoo 14) y pila OWL2 (Odoo 15 en adelante).
