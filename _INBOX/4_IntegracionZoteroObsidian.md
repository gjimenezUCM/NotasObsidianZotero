Flujo de integración de ambas herramientas. Para su funcionamiento es necesario tener instalado:
- En Zotero: [Better Bibtex](https://retorque.re/zotero-better-bibtex/installation/index.html)
- En Obsidian: [Zotero Integration](https://community.obsidian.md/plugins/obsidian-zotero-desktop-connector) y [Zotero Citations](https://community.obsidian.md/plugins/zotero-citations)Para usar el Zotero Citations es necesario habilitar el puerto de conexión de Zotero para permitir la integración con otras herramientas (
`Zotero > Settings > Advanced > Allow other applications...`)

# Artículos a partir de lecturas en Zotero

Una forma general de trabajo es:
1. Recopilar las publicaciones y añadirlas a Zotero usando el DOI. Si es necesario, añadir a mano el PDF.
2. Leerlas en el lector de Zotero, que permite subrayar y anotar.
3. Integrarlas a Obsidian con Zotero Integration. Por cada artículo leído se incorporará una nota siguiendo una plantilla. A modo de ejemplo en este vault se incluye la plantilla [[zotero-notes]]. También hay una explicada en https://github.com/rodrigolourencofarinha/Obsidian-Zotero-Templates. Para personalizarlas se usa un lenguaje de plantillas llamado [Nunjucks](https://mozilla.github.io/nunjucks/). Una parte muy buena de estas notas es que incluyen un enlace al PDF guardado en Zotero, por lo que en caso de no entender el contexto de un párrafo/nota recopilada se puede volver fácilmente a la fuente original.
4. Crear notas de agregación de artículos copiando/pegando de las notas anteriores y añadiendo las referencias de donde salen usando Zotero Citations o los enlaces a las notas (según está configurado este vault, ambos son equivalentes). Usamos notas aparte para evitar perder los contenidos escritos por nosotros (si volvemos a integrar una nota de Zotero se machaca lo que tuviésemos escrito). 

# Notas de vídeos

A veces podemos encontrar materiales interesantes en charlas que podemos ver en canales como Youtube. Para generar notas de lo que hemos visto:

- Usar el webclipper de Youtube para generar la nota
- Tomar notas directamente sobre la nota (webclipper crea duplicados si se vuelve a crear una nota)
- Para la toma específica de notas se puede usar Ytranscript, en el que guardas directamente fragmentos de los subtítulos (cuidado con los subtítulos autogenerados)

# Notas web

Si la lectura la hacemos directamente desde una página web podemos utilizar el resaltador de webclipper de Zotero. Posteriormente, usaremos el webclipper para crear una nota a partir de lo leído. Otras alternativas son, por ejemplo, https://web.hypothes.is/, que permite también compartir las anotaciones con otros miembros de la comunidad. También tiene un plugin de integración con Obsidian.
