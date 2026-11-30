Webclipper de obsidian para crear notas sobre vídeos de youtube
# Youtube

```json
{
	"schemaVersion": "0.1.0",
	"name": "YouTube",
	"behavior": "create",
	"noteContentFormat": "\n![{{title}}]({{schema:@VideoObject:embedUrl|replace:\"embed/\":\"watch?v=\"}})\n\n# Description\n\n{{schema:@VideoObject:description}}\n\n# Notes",
	"properties": [
		{
			"name": "title",
			"value": "{{title}}",
			"type": "text"
		},
		{
			"name": "year",
			"value": "{{schema:@VideoObject:uploadDate|date:\\\"YYYY\\\"}}",
			"type": "number"
		},
		{
			"name": "author",
			"value": "{{schema:@VideoObject:author}}",
			"type": "multitext"
		},
		{
			"name": "url",
			"value": "{{schema:@VideoObject:embedUrl|replace:\\\"embed/\\\":\\\"watch?v=\\\"}}",
			"type": "text"
		},
		{
			"name": "channel",
			"value": "{{schema:@VideoObject:author}}",
			"type": "text"
		},
		{
			"name": "published",
			"value": "{{schema:@VideoObject:uploadDate|date:\\\"YYYY-MM-DD\\\"}}",
			"type": "date"
		}
	],
	"triggers": [
		"https://www.youtube.com/watch?v="
	],
	"noteNameFormat": "{{schema:@VideoObject:name|safe_name|trim|camel}}",
	"path": "Talks",
	"context": "{{selectorHtml:.ytd-transcript-segment-list-renderer|first|replace:\\\"&nbsp;\\\":\\\" \\\"|join|markdown}}"
}
```
