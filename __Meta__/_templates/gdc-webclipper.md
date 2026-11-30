Plantillas para el Webclipper de obsidian. Para cada una de ellas, guardar el contenido en un json e importar en las preferencias del webclipper en el navegador

# GDC

```json
{
	"schemaVersion": "0.1.0",
	"name": "GDC",
	"behavior": "create",
	"noteContentFormat": "# Abstract\n\n{{selector:dd>p|last}}",
	"properties": [
		{
			"name": "title",
			"value": "{{title}}",
			"type": "text"
		},
		{
			"name": "author",
			"value": "{{selector:dl.player-info>dd|slice:1,3|join:\\\" - \\\"}}",
			"type": "multitext"
		},
		{
			"name": "year",
			"value": "{{published|date:\\\"YYYY\\\"}}",
			"type": "number"
		},
		{
			"name": "url",
			"value": "{{url}}",
			"type": "text"
		},
		{
			"name": "tags",
			"value": "{{selector:ul#tags>li|join}}",
			"type": "multitext"
		}
	],
	"triggers": [],
	"noteNameFormat": "{{title}}",
	"path": "Clippings"
}
```
