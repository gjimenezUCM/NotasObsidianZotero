Es una base de datos bibliográfica:
- Almacena datos de publicaciones y permite seleccionar y convertir usando diferentes formatos/estilos de publicación.
- Permite guardar también PDFs y anotarlos/subrayarlos
- Se integra con editores de texto 
- Tiene conectores web que permiten extraer datos de webs y crear tus propias anotaciones

# Importación de referencias

- Usando el DOI (icono varita mágica) del documento que queramos añadir.
- Usando Save to Zotero en el navegador (https://www.zotero.org/download/). Es un plugin de navegador que analiza la página en la que está y extrae de ella la información relevante para crear una referencia en Zotero. Se basa en el concepto de [_translator_](https://www.zotero.org/support/translators), que busca un patrón de URL y ejecuta un script en Javascript para extraer la información.
 
 
Podemos crear nuestros propios translators: `Tools > Developers > Translator Editor`. La carpeta en la que están los translators se puede ver en `Settings > Advanced > Data directory location: Show data directory` Son archivos javascript que usan filtros CSS para hacer scraping de la web y sacar los datos. Un ejemplo en [[gdc-translator]].


# Integración con Word y otros editores

El interés de tener la bibliografía en Zotero es que podemos utilizar esta base de datos en todos los artículos, informes y documentos que necesiten referencias bibliográficas. Desde el editor que usemos vamos a poder buscar citas, añadirlas al documento y, posteriormente, darlas el formato que sea más adecuado para el documento que estamos creando.

- Para editores de texto convencionales (como Word, OpenOffice, Google Docs...) están las integraciones de Zotero: https://www.zotero.org/support/word_processor_integration
- Si tenemos Zotero sincronizado en la nube también podemos usarlo desde Overleaf: https://docs.overleaf.com/citing-and-references/adding-citations-and-references
- Si usamos LaTeX, tanto en Overleaf como en otro editor, podemos crear un archivo .bib con las referencias bibliográficas que necesitemos, seleccionándolas desde Zotero y seleccionando en el menú contextual `BetterBibtex > Copy bibtex to Clipboard`