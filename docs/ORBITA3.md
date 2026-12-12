# Órbita 3: maquetación de ApexCore

## Enlaces

| Qué | Enlace |
|---|---|
| Aplicación publicada | [Dirección de Pages](https://afriiprogramacion.github.io/ApexCore/) · [Inicio local](../index.html) |
| Página de componentes | [Dirección de Pages](https://afriiprogramacion.github.io/ApexCore/componentes.html) · [Catálogo local](../componentes.html) |
| Archivo de Figma (versión "Entrega Órbita 2") | [Archivo general de ApexCore](https://www.figma.com/design/DAunPiULld1QmrHOPRYdXY/Wireframes-ApexCore) · [Escritorio](https://www.figma.com/design/DAunPiULld1QmrHOPRYdXY/Wireframes-ApexCore?node-id=61-2) · [Móvil](https://www.figma.com/design/DAunPiULld1QmrHOPRYdXY/Wireframes-ApexCore?node-id=86-131) |

Los enlaces de Figma abren el documento actual y los mockups de escritorio y móvil. La referencia de Órbita 2 no incluye un enlace a la versión histórica guardada.

## Decisiones

**Sass.** [main.scss](../sass/main.scss) importa con `@use` los parciales ITCSS. Settings define tokens, Tools proporciona mixins y no genera una capa de reglas. Generic aplica el reset, Elements da estilo a etiquetas, Objects distribuye el contenido, Components define las piezas y Utilities aplica ajustes comunes. El orden de aparición de `@layer` establece la cascada. Usé `&` para elementos, modificadores y estados, `@each` para asociar equipos y colores, y los mixins `from`, `until`, `flex-between` y `focus-ring`. La salida es [main.css](../css/main.css). Los archivos antiguos de estilo que no importa este punto de entrada quedan fuera de la entrega visual.

**Del sistema al código.** En [tokens](../sass/settings/_tokens.scss) los valores base alimentan las propiedades semánticas con `var()`. Titillium Web se carga en 400, 600 y 700. Las medidas tipográficas y los espacios usan rem. Los títulos de listado y de piloto se ajustan mediante `clamp()`. El rojo de acción se centraliza en `--apexcore-action-primary`. El texto inverso permanece blanco sobre superficies oscuras en ambos temas.

Contrasté las variables accesibles del marco Pilotos 1 con el proyecto. Por ejemplo, Figma usa `--apexcore-team-redbull` (#001A30) mientras el acento de las tarjetas existentes es `--team-red-bull` (#3671C6). Se conservan las dos referencias. También hay diferencias en Williams, Aston Martin, el neutro 400 y el divisor. Se mantuvieron los acentos locales de las tarjetas aprobadas y se recogieron por separado los valores de Figma. No se modificó el archivo de diseño ni se pudo confirmar la equivalencia de todas sus colecciones.

**Componentes.** El [catálogo](../componentes.html) muestra botones primario, secundario, contorno, transparente y peligro, campos, error asociado al correo, selección, interruptores, indicadores, navegación y tarjetas. Los controles se pueden recorrer con Tab. Los botones tienen estados de reposo, puntero, foco, pulsación y desactivación. Los campos usan `:user-invalid` y `aria-invalid`. Los desplegables del catálogo permiten revisar los colores de las once escuderías.

- [Inicio](../index.html) mantiene portada, destacados, próximo GP, calendario y campeón. [Pilotos](../pilotos.html) conserva los retratos y oscurece la parte más brillante del fondo para poder leer el texto blanco.
- [Escuderías](../escuderias.html) se añadió para cubrir las necesidades de DWEC fuera del alcance de los mockups de Órbita 2. Cada artículo combina una franja de equipo, un logotipo junto al nombre, dos figuras con sus nombres y campeonatos. Se mantienen los recuentos locales, sin verificar resultados deportivos. Se usa Audi para coincidir con Pilotos.
- [Academia](../academia.html) → [Los neumáticos](../seccion1.html) → [Ejercicio](../ejercicio1.html) conserva el personaje, el itinerario y los compuestos. El enlace de vuelta permite repetir el recorrido.
- [Configuración](../configuracion.html) reúne perfil, escudería favorita, apariencia, avisos y cuenta. Los enlaces internos permiten acceder a cada apartado sin ocultar contenidos. Las tablas de [usuarios](../gestion-usuarios.html) y [mensajes](../gestion-mensajes.html) se abren desde Administración y tienen desplazamiento local.
- [Acceso](../login.html), [registro](../registro.html), [recuperación](../recuperar.html) y [contacto](../contacto.html) muestran los controles y mensajes de ayuda. Los formularios usan validación HTML nativa y `method="dialog"` fuera de un diálogo para evitar un envío de red. En Chrome comprobé los cuatro formularios vacíos, con correo incorrecto y con datos válidos. También probé los consentimientos obligatorios, el reinicio de Contacto, el perfil y el cambio de contraseña. Los mensajes se asocian mediante `aria-describedby` y se muestran con `:user-invalid`. La contraseña nueva requiere ocho caracteres como mínimo, una mayúscula, una cifra y un símbolo. HTML no compara el valor de dos campos, por lo que la coincidencia entre contraseñas queda para DWEC.

**Diseño adaptable.** Los marcos de referencia miden 402 y 1920 píxeles de ancho. La documentación local no identifica anchos adicionales de personas. El [mapa de puntos de ruptura](../sass/tools/_mixins.scss) toma los valores de Settings.

| Umbral | Motivo |
|---|---|
| Base, incluida la vista de 402 px | Una tarjeta por fila y navegación visible sobre el contenido. |
| 48rem | Caben dos tarjetas con retratos. El ejercicio recupera sus dos columnas. |
| 64rem | Hay espacio para la barra lateral de 15rem y el área de trabajo. |
| 80rem | Escuderías pasa a tres columnas y el calendario de Inicio recupera su lateral. |
| 94rem | Inicio admite tres pilotos junto al calendario. |
| 100rem, incluida la vista de 1920 px | Pilotos admite cuatro tarjetas por fila. |

La [tarjeta de equipo](../sass/components/_teams.scss) se usa en el listado y el catálogo. A partir de 24rem de ancho propio, `@container` amplía el título y sitúa nombre y apellido en una línea si caben. En espacios más estrechos el apellido ocupa una línea propia.

**Modo oscuro.** `color-scheme: light dark` sigue al dispositivo y `light-dark()` selecciona los colores. La superficie de tarjeta pasa de blanco a #1E222A sobre el lienzo #0D1015. Ajusté texto secundario, navegación, botones, campos y fondos de la academia. Todas las páginas permiten elegir Claro, Oscuro o Sistema mediante radios y `:has()`. El selector está en Apariencia dentro de Configuración, al inicio del catálogo y junto al enlace de Configuración en las demás pantallas. La selección manual afecta al documento abierto. Para mantener un tema al navegar, se usa Sistema con la preferencia del dispositivo. El sistema reduce transiciones y animaciones con `prefers-reduced-motion`.

Comprobé en Brave las 14 páginas en claro y oscuro. Revisé capturas de 402, 820 y 1920 px, medí también 1024 y 1440 px y probé 320 px con tamaño raíz al 200 %. No se detectó desbordamiento horizontal del documento en la última prueba de anchura. El primer Tab enfoca el salto al contenido. No se hizo una auditoría completa con lector de pantalla.

En las tarjetas de equipo el contraste del texto principal es 15,94 a 1 en claro y 14,62 a 1 en oscuro. El secundario alcanza 5,39 y 9,59 a 1 respectivamente. El blanco sobre el rojo corporativo alcanza 4,97 a 1. Se revisaron 4.464 muestras de texto y fondo sólido en Chrome, con repeticiones por tema y ancho. En Pilotos se calculó aparte el extremo más claro posible del degradado, con blanco sobre la mezcla de Cadillac y el neutro 950. El contraste mínimo estimado es 4,97 a 1. Estas comprobaciones no certifican toda la aplicación.

## Uso de IA y pendientes

Codex ayudó en la revisión, el HTML y la documentación. El [CHANGELOG](CHANGELOG.md) detalla las intervenciones. Se consultaron el [enunciado y la rúbrica](https://envasador.github.io/diseno-interfaces-web/proyectos/orbita3/enunciado/) y los [apuntes de la órbita](https://envasador.github.io/diseno-interfaces-web/orbitas/orbita3/).

- Sass 1.109.0 compila sin errores. Nu validó los 14 HTML sin errores ni avisos. Al revisar CSS indicó que no reconoce `container-type` y `@container`. Se mantienen por el requisito de la rúbrica. Chrome aplicó 24 y 32 px al título según el ancho disponible.
- Falta confirmar el enlace específico de la versión «Entrega Órbita 2» de Figma. Escuderías se diseñó como pantalla adicional para DWEC.
- Los once logotipos de [`assets/escuderias/`](../assets/escuderias/) son imágenes WebP de 1024 × 1024 generadas con Gemini y facilitadas para la maqueta. No se ha certificado su fidelidad a las marcas oficiales. La cabecera sigue el tema de la tarjeta. En oscuro se muestran los logotipos en blanco mediante CSS, salvo el escudo de Ferrari, que conserva su fondo amarillo. Algunas equipaciones corresponden a otras temporadas. La siguiente tabla recoge la procedencia de los 59 recursos gráficos locales referenciados en los HTML.
- Son representaciones estáticas la búsqueda, los envíos, el acceso, la recuperación, la gestión, los cambios de contraseña y avatar, la persistencia de ajustes y la evaluación del ejercicio. Los controles nativos permiten seleccionar opciones sin lógica de cliente. No se ha añadido JavaScript.

**Procedencia de los recursos.** El recuento excluye archivos sin uso y cuenta una sola vez cada ruta, aunque se repita en el catálogo.

| Recursos | Cantidad | Evidencia y límites |
|---|---:|---|
| [Pilotos](../assets/drivers/) y [Academia](../assets/academy/) | 29 + 11 | El historial del proyecto documenta el uso de Gemini. Hay metadatos de Google con indicadores C2PA de generación mediante IA. |
| [Escuderías](../assets/escuderias/) | 11 | Imágenes de Gemini aportadas para esta maqueta. No consta una licencia de las marcas. |
| [Monoplaza](../assets/cars/monoplaza.jpeg) | 1 | Indicadores C2PA de Google y de generación mediante IA. Nano Banana 3. |
| [Identidad de ApexCore](../assets/brand/img2.png) | 1 | Incorporada en el commit `bb0cdd3`. ChatGPT. |
| [Circuito de Baréin](../assets/circuits/circuitoB.jpg) | 1 | Incorporado en `5410df7`. Imagen encontrada en Google. |
| [Banderas](../assets/flags/) | 5 | Australia, China, Japón, Arabia Saudita y Baréin, incorporadas en `fd550ff`. Wikipedia. |

Se localizaron las etiquetas `c2pa.created` y `trainedAlgorithmicMedia` en 52 archivos sin verificar criptográficamente las firmas. Estos datos describen el origen declarado y no acreditan derechos de uso. Queda pendiente reunir los permisos o fuentes originales y optimizar las imágenes para Órbita 4. La tipografía Titillium Web se sirve desde Google Fonts bajo [SIL Open Font License 1.1](https://raw.githubusercontent.com/google/fonts/main/ofl/titilliumweb/OFL.txt).