Es un gestor de notas que nos permiten tomar notas para crear una base de conocimiento personal (notas enlazadas), dando soporte a los métodos Zettelkasten y Digital gardens. Cada nota es un archivo en Markdown. Tiene una gran cantidad de plugins que lo hacen altamente personalizable. Además, como todo el contenido es en formato texto podemos sincronizarlo fácilmente con un sistema de control de versiones, sin necesidad de usar Obsidian Sync (servicio de pago). Además, podemos tener todas las bases de conocimientos (_vaults_) que queramos y de manera independiente.

Este vault está configurado para que cada nota nueva se guarde en la carpeta `_INBOX`.

## Notas enlazadas

El verdadero poder de Obsidian es que unas notas están enlazadas con otras mediante enlace tipo Wiki (`[[ ]]`). Esto permite navegar fácilmente entre notas. Además, nos permite visualizar todos estos enlaces en nuestra base de conocimiento usando el _Graph View_.

![[obsidian_graphView.webp]]

## Tags

En cualquier punto de nuestra nota podemos añadir etiquetas o tags, que nos pueden servir para poder buscar más fácilmente ciertos tipos de notas. 

#obsidian #tags

Se ha instalado el plugin [TagFolder](https://community.obsidian.md/plugins/obsidian-tagfolder) ya que facilita la gestión y la búsqueda de documentos por etiquetas. 

## Imágenes

Con Obsidian es muy fácil añadir imágenes a una nota ya que basta con arrastrarla desde el navegador o desde el explorador de archivos. Gracias al plugin [Paste Image Rename](https://community.obsidian.md/plugins/obsidian-paste-image-rename) podemos renombrar las imágenes en el momento en el que se añaden a la nota y guardarlas donde queramos (ahora se guardan en `__Meta__/_images`)


## Propiedades

Podemos añadir en la cabecera de una nota una serie de [propiedades o metadatos](https://obsidian.md/help/properties) con el fin de poder hacer búsquedas, filtros, o almacenar información adicional de la nota de una manera estructurada. 

Se ponen al principio de la nota siguiendo este formato:

```
---
prop1: value
prop2: value
---
```

## Webclipper

Es un plugin de navegador que permite crear notas automáticamente desde una página web. Para ello hay que instalar la extensión de navegador de [Obsidian Webclipper](https://obsidian.md/help/web-clipper). Como en [[2_Zotero#Importación de referencias|Zotero]], se pueden crear importadores personalizados de acuerdo al patrón de la URL. Ejemplos:
- [[youtube-webclipper]]
- [[gdc-webclipper]]

Desde las opciones el navegador se pueden crear los webclippers y luego exportarlos/importarlos en json.

Con el webclipper también se puede subrayar texto (_highlights_) en la web y crear notas con ese texto subrayado. Cada vez que se importa una nota a Obsidian se actualiza con los cambios que se hayan incluido desde la última vez (incluyendo el nuevo texto que se haya subrayado).

También se ha incluido el plugin [Ytranscript](https://community.obsidian.md/plugins/ytranscript) que permite conseguir los subtítulos de un vídeo de Youtube de modo que se puedan copiar directamente en nuestras notas.