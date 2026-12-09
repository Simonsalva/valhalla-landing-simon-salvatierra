# Bitácora de Prompts · Proyecto Valhalla

Declaración de uso de Inteligencia Artificial (Gemini) como asistente puntual de arquitectura, depuración y validación técnica durante el desarrollo de la landing page **Valhalla**.

---

## 1. Definición de Arquitectura Visual y Restricciones Técnicas
* **Prompt utilizado:** *"Actúa como asesor de diseño web en HTML y CSS. Para el proyecto 'Valhalla' (lema: 'Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable'), ¿cuáles son las mejores decisiones técnicas y visuales considerando que el core debe ir en CSS vanilla propio, sin JavaScript, en una sola página (`index.html`), usando Tailwind únicamente por CDN en la sección Plus A?"*

* **Propósito y resultado obtenido:** Establecer la separación de responsabilidades entre el CSS vanilla del *core* y Tailwind CSS para el *Plus A*, definiendo patrones nativos de HTML5/CSS3 (`scroll-behavior: smooth`, validación nativa de formularios y ausencia de lógica JS).

## 2. Sistema de Diseño, Tokens CSS y Hero Section
* **Prompt utilizado:** *"A partir de esta referencia visual y la tabla oficial de tokens (`--color-bg: #0D121C`, `--color-surface: #1C2333`, `--color-accent: #D6F98A`, `--color-muted: #8A93A6`, tipografía Inter y radios de 999px/24px), ¿cómo implemento en CSS vanilla el encabezado `#home`, el degradado del título principal y el formulario tipo píldora con validación de error sin JavaScript?"*
* **Propósito y resultado obtenido:** Construcción de las variables `:root` en `css/styles.css`, implementación de gradientes radiales/lineales de fondo y validación de correos inválidos mediante pseudoclases nativas (`:not(:placeholder-shown):invalid`).

## 3. Auditoría de Semántica HTML y Estructura One-Page
* **Prompt utilizado:** *"Revisa la congruencia semántica de mi estructura HTML actual para asegurar que todos los enlaces del menú (`#home`, `#about`, `#services`, `#faq`, `#testimonials`, `#precios`) apunten a secciones internas válidas dentro de un único `index.html`, sin enlaces rotos ni etiquetas sin cerrar."*
* **Propósito y resultado obtenido:** Consolidación de todo el contenido en un único documento `index.html`, corrección de etiquetas de cierre (`</nav>`, `</div>`) y limpieza de rutas relativas para compatibilidad con servidores locales y GitHub.

## 4. Componentes Desplegables Sin JavaScript (Sección FAQ)
* **Prompt utilizado:** *"Para la sección de preguntas frecuentes (`#faq`), necesito que las respuestas sean desplegables sin utilizar JavaScript ni atributos `onclick`. ¿Es posible lograrlo con listas `<ul>` y `<li>` o qué alternativa semántica en HTML5 y CSS puro debo emplear?"*
* **Propósito y resultado obtenido:** Implementación de acordeones accesibles combinando listas (`<ul><li>`) con elementos nativos `<details>` y `<summary>`, estilizando los estados abierto/cerrado con el selector `details[open]` y el pseudoelemento `::after`.


## 5. Reorganización de Estructura de Carpetas y Control de Versiones en Git
* **Prompt utilizado:** *"¿Cómo reorganizo la estructura de carpetas del repositorio (`css/styles.css`, `assets/img/`, `assets/icons/`) y actualizo la URL remota tras renombrar el proyecto en GitHub, conservando intacto el historial y las marcas de tiempo de mis commits anteriores?"*
* **Propósito y resultado obtenido:** Uso de `git remote set-url`, rutas relativas limpias para los recursos gráficos y registro ordenado de la estructura final en la rama `main`.

## Reflexión: ¿En qué momento la IA dio algo incorrecto y cómo lo detecté?
1. **Versión del CDN de Tailwind:** En una primera sugerencia, la IA recomendó usar el CDN de Tailwind v4 (`@tailwindcss/browser@4.1.18`), el cual no utiliza el bloque `tailwind.config` en JavaScript. Lo detecté al contrastar con los requisitos de la prueba, que exigían explícitamente Tailwind CSS v3 (`3.4.17`) con `tailwind.config` y `preflight: false`, por lo que solicité la migración inmediata a la v3.
2. **Placeholders genéricos en URLs y textos:** Al pedir ayuda para Git, la IA incluyó el texto literal `TU-USUARIO` en el comando `git remote set-url`, lo que arrojó `Repository not found` en la terminal; lo corregí inspeccionando mi configuración local y colocando mi usuario real de GitHub. Asimismo, en las primeras propuestas de secciones generó precios y nombres de clientes ficticios que reemplacé manualmente tras revisar la lista de textos oficiales del documento.
