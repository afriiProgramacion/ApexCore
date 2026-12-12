**Restricciones Técnicas:** Lo de la restricción técnica que aparece en mi brief del proyecto, me la dió gemini
**Cambios en el brief original creado por mi**: En un principio mi aplicación iba a tener rachas y chats con amigos y cosas así, pero gemini me dijo que mejor las eliminara que iba a ser demasiado complejo
**Enfoque del MVP**: Gemini me dió gran parte del MVP porque yo no sabía por dónde empezar


# ÓRBITA 2

# CHANGELOG – ApexCore · Órbita 2

Registro de las intervenciones de inteligencia artificial realizadas durante la Órbita 2. Se documentan las peticiones, los resultados obtenidos, lo que se conservó y las modificaciones posteriores.

## 1. Identidad visual y paleta de colores

**Petición:** definir una identidad visual y cromática para ApexCore, una aplicación relacionada con la Fórmula 1.

**Resultado:** propuesta de una paleta basada en rojo, azul oscuro y colores neutros.

**Se conservó:**
- Rojo principal `#E10600`.
- Azul secundario `#001A30`.
- Uso de colores neutros para fondos y superficies.

**Se modificó:** se organizaron los colores en escalas y se adaptaron a las necesidades de la interfaz.

## 2. Variables primitivas y semánticas

**Petición:** recibir orientación para organizar las variables de Figma y crear un sistema de diseño reutilizable.

**Resultado:** estructura de colecciones primitivas y semánticas.

**Se conservó:** la separación entre valores de color y usos semánticos.

**Se modificó:** se completaron las escalas Red, Blue y Neutral del 50 al 900; se ampliaron las variables semánticas y se añadieron tokens de espaciado y radios. También se configuró la sintaxis CSS.

## 3. Modo oscuro

**Petición:** crear el modo oscuro y corregir los elementos que no se adaptaban correctamente.

**Resultado:** configuración de los modos claro y oscuro y revisión de los colores de las pantallas.

**Se conservó:** la identidad cromática y la estructura de los mockups.

**Se modificó:** se corrigieron referencias de variables, se vinculó el fondo principal de las pantallas a variables semánticas y se asignaron los modos correspondientes a escritorio y móvil. También se corrigieron conexiones de navegación que regresaban a pantallas claras desde el modo oscuro.

## 4. Gráficos estadísticos

**Petición:** generar un gráfico de líneas con las estadísticas de cuatro pilotos.

**Resultado:** gráfico lineal para representar las estadísticas.

**Se conservó:** la representación mediante líneas.

**Se modificó:** se solicitaron versiones con fondo blanco y posteriormente sin fondo para facilitar su integración en el diseño.

## 5. Rediseño de wireframes

**Petición:** rediseñar los wireframes siguiendo el diseño visual de los mockups.

**Resultado:** adaptación de las pantallas de escritorio y móvil.

**Cambio solicitado:** mantener intactos los wireframes originales y crear páginas independientes para los rediseños.

**Se conservó:** la estructura funcional de las pantallas como referencia.

**Se modificó:** los rediseños se realizaron exclusivamente con blanco, negro y grises, sin imágenes. Se revisaron los elementos que conservaban colores ajenos a la escala monocromática.

## 6. Componentes

**Petición inicial:** corregir y completar la biblioteca de componentes.

**Primer resultado:** componentes genéricos que no representaban suficientemente los mockups reales.

**Cambio solicitado:** utilizar los elementos que aparecen realmente en ApexCore, tanto en escritorio como en móvil.

**Resultado final:**
- Navegación lateral de escritorio.
- Navegación inferior móvil.
- Tarjetas de pilotos.
- Filas de clasificación.
- Selector de circuito.
- Tarjetas de aprendizaje.
- Fila de calendario.
- Tarjeta de siguiente Gran Premio.
- Control de ajustes.
- Botones con estados.
- Componentes con variantes y propiedades editables.

**Se conservó:** la apariencia de los elementos reales de los mockups.

**Se modificó:** se añadieron conjuntos de variantes para botones, tarjetas de pilotos, selectores y switches; se vincularon variables de espaciado y radios a botones y campos.

## 7. Selector desplegable de circuitos

**Petición:** crear un selector desplegable en la versión móvil y corregir su interacción para que pudiera abrirse y cerrarse.

**Resultado:** se creó una propuesta de menú desplegable.

**Cambio solicitado:** finalmente se decidió eliminar la interacción.

**Se conservó:** el selector estático original.

**Se modificó:** se retiró el menú añadido y se eliminaron sus reacciones.

## 8. Guía de estilo

**Petición:** completar la documentación visual del sistema de diseño.

**Resultado:** guía con color, tipografía, elevación, retícula, espaciado, radios y decisiones de diseño.

**Se conservó:** la identidad cromática y tipográfica de ApexCore.

**Se modificó:** se corrigieron las referencias de color, se documentaron las escalas completas y se vincularon las muestras tipográficas a sus estilos reales.

## 9. Revisión de calidad

**Petición:** revisar los requisitos de la entrega y corregir los elementos pendientes.

**Resultado:** auditoría de variables, estilos, componentes, wireframes y conexiones de prototipo.

**Se conservó:** la estructura original del proyecto y las pantallas de la Órbita 1.

**Se modificó:**
- Se corrigió el color del azul secundario en la guía.
- Se completaron los tokens de espaciado y radios.
- Se añadieron estados de botones y campos.
- Se corrigió el color residual de los interruptores de los wireframes móviles rediseñados.
- Se revisaron los destinos de navegación de las pantallas oscuras.

## 10. Criterio de uso de IA

La inteligencia artificial se ha utilizado como herramienta de apoyo, no como sustitución del criterio de diseño. Los resultados se han revisado, adaptado o descartado cuando no cumplían los requisitos o no representaban correctamente los mockups reales.

# CHANGELOG – ApexCore · Órbita 3

**Autora:** África Galindo Sánchez

## 1. Desarrollo del proyecto

Durante Órbita 3 he trabajado en la implementación de los diseños realizados previamente en Figma, trasladando el sistema de diseño de ApexCore a una aplicación web mediante HTML5 y Sass.

El desarrollo se ha realizado de manera progresiva, trabajando individualmente en cada pantalla y tomando como referencia los apuntes de clase y los requisitos del enunciado.

### Trabajo realizado durante la órbita

- Definición y adaptación de los tokens del sistema de diseño.
- Organización inicial de los archivos Sass.
- Implementación de la tipografía, colores, espaciados y componentes.
- Maquetación de la pantalla de Inicio.
- Diseño y maquetación de las tarjetas de pilotos.
- Desarrollo de la pantalla de Academia.
- Implementación del recorrido visual de aprendizaje.
- Maquetación del ejercicio de emparejamiento de neumáticos.
- Selección, preparación y organización de recursos gráficos.
- Revisión de la coherencia visual entre las diferentes pantallas.
- Corrección progresiva de errores de maquetación.
- Adaptación de los diseños a partir de las observaciones del profesor.

Las decisiones de diseño, la identidad visual, la estructura de la aplicación y la revisión de los resultados han sido dirigidas por mí.

## 2. Asistencia mediante ChatGPT

**Periodo:** Durante el desarrollo de Órbita 3.

**Objetivo:** Resolver dudas técnicas, comprender los conceptos explicados en clase y recibir apoyo durante la implementación de los diseños.

### Intervenciones

- Orientación sobre la organización de Sass y sus parciales.
- Explicación de la arquitectura ITCSS y la metodología BEM.
- Ayuda con la definición y utilización de variables y tokens.
- Resolución de errores de compilación de Sass.
- Asistencia en la maquetación de Inicio, Pilotos y Academia.
- Propuestas y fragmentos de código HTML y Sass para determinados componentes.
- Ayuda con la distribución del recorrido de aprendizaje.
- Corrección de la composición del ejercicio de neumáticos.
- Revisión de colores, espaciados, tipografía y contraste.
- Elaboración de prompts para la generación de recursos gráficos.
- Preparación de instrucciones para otras herramientas de asistencia al desarrollo.
- Orientación sobre los requisitos del enunciado y la rúbrica de evaluación.

**Valoración:** ChatGPT se ha utilizado como herramienta de apoyo técnico y aprendizaje, proporcionando explicaciones, propuestas y código que he ido incorporando, modificando y revisando durante el desarrollo.

## 3. Generación de recursos gráficos mediante IA

**Herramienta:** Gemini (Nano Banana).

**Objetivo:** Obtener recursos gráficos adaptados a la identidad visual de ApexCore.

Se ha utilizado esta herramienta como apoyo para la preparación de imágenes destinadas a las tarjetas de pilotos y a los contenidos visuales de Academia, incluyendo ilustraciones relacionadas con los neumáticos y los elementos del recorrido de aprendizaje.

La selección de imágenes, su organización y las decisiones sobre su integración visual han formado parte de mi trabajo en el proyecto.

La generación mediante inteligencia artificial no garantiza que los recursos estén libres de derechos. Queda pendiente comprobar y documentar las condiciones de uso correspondientes.

## 4. Propuestas de rediseño de Escuderías

**Herramienta:** OpenCode.

**Objetivo:** Recibir asistencia para completar la pantalla de Escuderías y conseguir una composición coherente con el resto de ApexCore.

Se realizaron diferentes propuestas de tarjetas utilizando los colores identificativos de los equipos, fotografías de pilotos y datos de las escuderías.

Los primeros resultados presentaban problemas de contraste, jerarquía visual y coherencia con el sistema de diseño.

Tras revisar las propuestas, decidí descartar los diseños que no se ajustaban a la identidad visual del proyecto, especialmente aquellos que utilizaban degradados excesivos, abreviaturas dentro de círculos y composiciones similares a paneles administrativos.

Estas propuestas sirvieron para identificar los elementos que debían corregirse en la implementación definitiva.

## 5. Corrección de Escuderías

**Fecha:** 12 de diciembre de 2026.

**Herramienta:** Codex.

**Objetivo:** Corregir los problemas visuales de Escuderías siguiendo las indicaciones de diseño establecidas previamente.

### Cambios realizados con asistencia de IA

- Reorganización de la estructura de las tarjetas.
- Eliminación de los degradados completos y las abreviaturas circulares.
- Incorporación de una franja identificativa con el color de cada equipo.
- Reutilización de las fotografías de los pilotos.
- Mejora de la jerarquía visual y del contraste.
- Adaptación de la retícula a una, dos o tres columnas.
- Eliminación de alturas fijas innecesarias.
- Integración de los estilos en la arquitectura Sass.

La intervención se realizó siguiendo mis indicaciones sobre la estética deportiva y minimalista de ApexCore, tomando como referencia las pantallas desarrolladas anteriormente.

## 6. Revisión técnica y finalización de Órbita 3

**Fecha:** 12 de diciembre de 2026.

**Herramienta:** Codex.

**Objetivo:** Realizar una revisión general del trabajo desarrollado durante la órbita, completar los aspectos pendientes y adaptar la implementación a los requisitos técnicos del profesor.

### Arquitectura y estilos

- Reorganización de los estilos activos según las capas de ITCSS.
- Revisión de la nomenclatura BEM.
- Separación de los estilos de los diferentes componentes.
- Adaptación de propiedades personalizadas y tokens semánticos.
- Utilización de unidades rem.
- Incorporación de estados interactivos y foco de teclado.
- Implementación de una consulta de contenedor.
- Compilación de Sass en css/main.css.

### Revisión de pantallas

- Revisión de los catorce documentos HTML.
- Conservación de la composición visual de Inicio, Pilotos y Academia.
- Corrección de la navegación móvil.
- Revisión de las rutas y enlaces internos.
- Corrección de elementos de formulario.
- Revisión de las pantallas de configuración y gestión.
- Corrección de la navegación del ejercicio.
- Incorporación de la preferencia de equipo.
- Finalización del catálogo de componentes.

### Accesibilidad y responsive

- Revisión del contraste de los textos.
- Corrección de desbordamientos.
- Revisión de la ampliación del tamaño del texto.
- Incorporación de estilos de foco.
- Adaptación de la navegación a diferentes tamaños de pantalla.
- Incorporación de preferencias de movimiento reducido.
- Revisión de los nombres accesibles de los controles.

### Documentación

- Actualización de README.md.
- Revisión y actualización de ORBITA3.md.
- Documentación de decisiones técnicas y limitaciones.

Esta intervención se ha realizado sobre el proyecto que he desarrollado durante la órbita, utilizando la inteligencia artificial como apoyo para completar, corregir y revisar la implementación existente.

## 7. Corrección del modo claro y oscuro

**Fecha:** 12 de diciembre de 2026.

**Herramienta:** Codex.

**Objetivo:** Corregir el comportamiento del selector de apariencia y mejorar la consistencia entre pantallas.

- Revisión de los controles de apariencia.
- Incorporación del selector de tema en las pantallas que carecían de él.
- Corrección del ejemplo duplicado del catálogo.
- Revisión de la adaptación visual de los componentes.

La implementación se ha realizado exclusivamente mediante HTML y CSS, sin utilizar JavaScript.

La selección manual del tema es local a cada página y no se conserva durante la navegación.

## 8. Comprobaciones técnicas

Durante la revisión final asistida mediante IA se realizaron las siguientes comprobaciones:

- Compilación de Sass sin errores.
- Validación de los documentos HTML mediante Nu.
- Comprobación de las consultas de contenedor en Chrome.
- Revisión de capturas a diferentes tamaños de pantalla.
- Comprobaciones de contraste sobre fondos sólidos y degradados.
- Revisión inicial de la navegación mediante teclado.
- Comprobación de nombres accesibles de los controles.

El validador CSS informó de dos construcciones relacionadas con consultas de contenedor que no reconocía, aunque se comprobó su aplicación en Chrome.

No se han verificado exhaustivamente todas las combinaciones de estados interactivos.

## 9. Limitaciones y aspectos pendientes

- Verificación de las licencias de determinados recursos gráficos.
- Actualización de los mockups de Figma cuando existan diferencias justificadas.
- Comprobación definitiva del despliegue en GitHub Pages.
- Revisión exhaustiva de todos los estados de accesibilidad.
- Persistencia de la selección manual del tema entre páginas.

Durante la revisión automatizada, las direcciones de GitHub Pages devolvieron un error 404.

La lógica correspondiente a Desarrollo Web en Entorno Cliente se encuentra en un proyecto independiente y queda fuera del alcance de esta implementación.

## 10. Reflexión sobre el uso de inteligencia artificial

ApexCore es un proyecto que he diseñado y desarrollado progresivamente desde las órbitas anteriores.

Durante Órbita 3 he utilizado herramientas de inteligencia artificial para resolver dudas, obtener explicaciones, generar recursos gráficos y completar determinadas tareas de implementación y revisión técnica.

He participado activamente en la maquetación, la toma de decisiones, la selección de recursos y la revisión de los resultados, descartando aquellas propuestas que no se ajustaban a mi diseño.

Las herramientas de inteligencia artificial han contribuido a diferentes partes del código, especialmente durante la revisión y finalización técnica del proyecto.

El uso de estas herramientas queda registrado para mantener la transparencia del proceso de desarrollo y facilitar la identificación de las intervenciones realizadas.


