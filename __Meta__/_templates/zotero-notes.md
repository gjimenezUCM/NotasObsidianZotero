>[!info] Metadata  
> {%- for creator in creators %} {%- if creator.name == null %} **{{creator.creatorType | capitalize}}**:: {{creator.lastName}}, {{creator.firstName}}{%- endif %}
> {%- if creator.name %}**{{creator.creatorType | capitalize}}**:: {{creator.name}}{%- endif %}{% endfor %}   
> **Title**:: {{title}}    
> **Year**:: {{date | format("YYYY")}}     
> **Citekey**:: @{{citekey}}    
> {%- if itemKey %}**itemKey**:: {{itemKey}}{%- endif %}
> {%- if itemType %}**itemType**:: {{itemType}}{%- endif %}    
> {%- if itemType == "journalArticle" %}**Journal**:: *{{publicationTitle}}* {%- endif %}    
> {%- if volume %}**Volume**:: {{volume}} {%- endif %}    
> {%- if issue %}**Issue**:: {{issue}} {%- endif %}     
> {%- if itemType == "bookSection" %}**Book**:: {{publicationTitle}} {%- endif %}    
> {%- if publisher %}**Publisher**:: {{publisher}} {%- endif %}    
> {%- if place %}**Location**:: {{place}} {%- endif %}     
> {%- if pages %} **Pages**:: {{pages}} {%- endif %}    
> {%- if DOI %}**DOI**:: {{DOI}} {%- endif %}    
> {%- if ISBN %}**ISBN**:: {{ISBN}} {%- endif %}
 
> [!zot-link] Link
> {%- for attachment in attachments | filterby("path", "endswith", ".pdf") %}  
>  [{{attachment.title}}](file://{{attachment.path | replace(" ", "%20")}})  {%- endfor -%}.

> [!Cite]  
> {{bibliography}}

> [!Abstract]  
> {%- if abstractNote %}  
> {{abstractNote}}  
> {%- endif -%}




{%- macro calloutHeader(type, color) -%}  
{%- if type == "highlight" -%}  
<mark style="background-color: {{color}};color:black ">Highlight</mark>  
{%- endif -%}
{%- if type == "text" -%}  
Note  
{%- endif -%}  
{%- endmacro -%}

{%- set annots = annotations | filterby("date", "dateafter", lastExportDate) -%}  
{%- if annots.length > 0 %}
## Annotations

### Imported: {{importDate | format("YYYY-MM-DD h:mm a")}}

{% for annot in annots %}  
> {{calloutHeader(annot.type, annot.color)}}  
{%- if annot.annotatedText %}  
> {{annot.annotatedText | nl2br}}  
{%- endif -%}
{%- if annot.imageRelativePath %}  
> ![[{{annot.imageRelativePath}}]]  
> 
{%- endif %}  
> [page {{annot.page}}](zotero://open-pdf/library/items/{{annot.attachment.itemKey}}?page={{annot.page}})  

{%- if annot.comment %}
> - {{annot.comment | nl2br}}  

{% endif %}
{% endfor %}  
{% endif -%}
