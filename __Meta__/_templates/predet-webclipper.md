Un webclipper de obsidian predeterminado que permite crear notas con el texto que hayamos subrayado en la web

```json
{
	"schemaVersion": "0.1.0",
	"name": "Predeterminado",
	"behavior": "create",
	"noteContentFormat": "# Highlights\n\n{{highlights|map: item => item.text|join:\"\\n\\n\"}}",
	"properties": [
		{
			"name": "title",
			"value": "{{title}}",
			"type": "text"
		},
		{
			"name": "source",
			"value": "{{url}}",
			"type": "text"
		},
		{
			"name": "author",
			"value": "{{author|split:\\\", \\\"|wikilink|join}}",
			"type": "multitext"
		},
		{
			"name": "published",
			"value": "{{published}}",
			"type": "date"
		},
		{
			"name": "created",
			"value": "{{date}}",
			"type": "date"
		},
		{
			"name": "description",
			"value": "{{description}}",
			"type": "text"
		},
		{
			"name": "tags",
			"value": "clippings",
			"type": "multitext"
		}
	],
	"triggers": [],
	"noteNameFormat": "{{title}}",
	"path": "Clippings"
}
```
