## checkArticle
Query-URL: `/checkArticle`

Query-Parameter:

| Name          | Kurzerklärung                                                     |
| ------------- | ----------------------------------------------------------------- |
| `title`       | Titel des ausgewählten (Sub-) Articles                            | 
| `mainArticle` | Titel des übergeordneten Artikels (falls title ein Subarticle ist)|
| `type`        | Typ des in `title` angegebenen Artikels                           |

Erläuterung: 
Startet den Webcrawling-Prozess für diesen Artikel.

Response-Type: `text/plain`

Gibt eine Liste von Übereinstimmungen und den Originaltext zurück.
## getArticles
Query-URL: `/articles/{title}`

Path-Parameter:

| Name          | Kurzerklärung                                                     |
| ------------- | ----------------------------------------------------------------- |
| `title`       | Titel(sequenz) des ausgewählten Articles                          | 

Response-Type: `text/plain`

Gibt ein JSON-Objekt mit allen Artikeln zurück, die die angegebene Sequent `title`enthalten

## getJSON
Query-URL: `/all/{node}`

Path-Parameter:

| Name          | Kurzerklärung                                                     |
| ------------- | ----------------------------------------------------------------- |
| `node`        | Titel des Knotens im Graph                                        | 

Response-Type: `text/plain`

Gibt ein JSON-Objekt mit allen HAS-Beziehungen und Konten zurück, wobei Node als Zentrum des Graphen gilt.
