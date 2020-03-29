## Gráficos

### Indice
* [Agregar gráficos Mermaid](https://github.com/lopezezequiel/stufftracker/wiki/_new#agregar-gr%C3%A1ficos-mermaid)
* [Agregar gráficos de draw.io](https://github.com/lopezezequiel/stufftracker/wiki/_new#agregar-gr%C3%A1ficos-de-drawio)


### Agregar gráficos Mermaid

Es el método preferido porque es compatible con muchas herramientas y librerías.

**Pasos:**
1. Generar el gráfico en [Mermaid Live Editor](https://mermaid-js.github.io/mermaid-live-editor)
2. Copiar el código haciendo click en el link que dice *Copy Markdown* y pegar en la wiki. 
3. Agregar el código mermaid para poder editarlo en el futuro(ya que no pude decodificar el link correctamente para sacar el código mermaid). 

**Ejemplo:**

[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbiAgQVtDaHJpc3RtYXNdIC0tPnxHZXQgbW9uZXl8IEIoR28gc2hvcHBpbmcpXG4gIEIgLS0-IEN7TGV0IG1lIHRoaW5rfVxuICBDIC0tPnxPbmV8IERbTGFwdG9wXVxuICBDIC0tPnxUd298IEVbaVBob25lXVxuICBDIC0tPnxUaHJlZXwgRltmYTpmYS1jYXIgQ2FyXVxuXHRcdCIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In19)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbiAgQVtDaHJpc3RtYXNdIC0tPnxHZXQgbW9uZXl8IEIoR28gc2hvcHBpbmcpXG4gIEIgLS0-IEN7TGV0IG1lIHRoaW5rfVxuICBDIC0tPnxPbmV8IERbTGFwdG9wXVxuICBDIC0tPnxUd298IEVbaVBob25lXVxuICBDIC0tPnxUaHJlZXwgRltmYTpmYS1jYXIgQ2FyXVxuXHRcdCIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In19)
<details><summary>Código</summary><p>

```mermaid
graph TD
  A[Christmas] -->|Get money| B(Go shopping)
  B --> C{Let me think}
  C -->|One| D[Laptop]
  C -->|Two| E[iPhone]
  C -->|Three| F[fa:fa-car Car]
```

</p></details>

### Agregar gráficos de draw.io
Pueden leer [acá](https://github.com/jgraph/drawio/wiki/Embed-Diagrams) como se hace