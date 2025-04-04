### ChatBot Message Rendering Markdown Support

The chatbot message rendering supports the following spec:
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
  - See cheatsheet & example here: https://sindresorhus.com/github-markdown-css/
- TeX math rendering via KaTeX
  - Usage & Instruction: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions
- [Definition Lists Syntax of php-markdown](https://michelf.ca/projects/php-markdown/extra/#def-list)
- [Auto turn soft line endings into hard breaks](https://github.com/remarkjs/remark-breaks#when-should-i-use-this)
- [Extended Table Syntax](https://www.npmjs.com/package/remark-extended-table#user-content-extended-table-syntax)
- Auto Code Syntax Highlight for various language via [react-syntax-highlighter](https://github.com/react-syntax-highlighter/react-syntax-highlighter) & [prismjs](https://prismjs.com/)
  - Supported languages can be found [here](https://prismjs.com/#supported-languages)

### Other Markdown Extensions Supported in Chat Message

#### GeoSpatial Data on the map
- Can render GeoJson data on a map
- e.g. 
````
```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {},
      "geometry": {
        "coordinates": [
          [
            [
              149.79109138153524,
              -32.66808409919777
            ],
            [
              148.22665820753275,
              -33.102753729773575
            ],
            [
              148.74861719862764,
              -34.43057138277997
            ],
            [
              149.78784656185582,
              -35.110855070136026
            ],
            [
              151.2678868553843,
              -34.28154310174517
            ],
            [
              151.88096730855978,
              -33.56999444965268
            ],
            [
              149.79109138153524,
              -32.66808409919777
            ]
          ]
        ],
        "type": "Polygon"
      }
    }
  ]
}
```
````

![CleanShot 2024-12-20 at 11 53 04@2x](https://github.com/user-attachments/assets/0da9e8a5-257d-4d1e-a866-1e71e79e4b16)


#### Show Protein 3D Structure

- Supply [uniprot accession number](https://www.uniprot.org/help/accession_numbers) within the `protein3dViewer` code block to draw the viewer within the chat message. e.g.
````
```protein3dViewer
Q7X0P3
```
````
![CleanShot 2024-12-20 at 11 53 39@2x](https://github.com/user-attachments/assets/bb668b59-54af-4336-86b9-eea2d17bad44)


- You can optionally supply JS code (run in a [sandbox](https://github.com/nyariv/SandboxJS)) to access supplied protein structure query/manipulate APIs. 
- API interface:
```typescript
export interface ViewerApiType {
    query: (
        queryScript:
            # support query language are "mol-script" | "pymol" | "vmd" | "jmol"
            | { expression: string; language: SupportQueryLanguageTypes }
            | string
    ) => any;
    showMessage: (
        msg: string,
        title?: string,
        timeoutMs?: number,
        key?: string
    ) => void;
    highlight: (loci: any) => void;
    clearHighlight: () => void;
    select: (loci: any) => void;
    deselect: (loci: any) => void;
    deselectAll: () => void;
    focus: (loci: any) => void;
    extendFocus: (loci: any) => void;
    clearFocus: () => void;
    zoomToLoci: (loci: any) => void;
    resetCamera: () => void;
    Script: any;
    Structure: any;
    StructureSelection: any;
    PluginCommands: any;
}
```

Here is an example:

````
```protein3dViewer
Q7X0P3
const loci = api.query("(sel.atom.res (in-range atom.resno 130 180))");
api.select(loci);
api.zoomToLoci(loci);
```
````
> in above example: line 1 runs query and return loci. line 2 & 3 select & zoomTo the query result (loci). See screenshot below:

![CleanShot 2024-12-20 at 11 54](https://github.com/user-attachments/assets/3e6f263b-95b3-477c-bb52-91032251d0f9)


- i.e. any content (if any) from the second line will be treated as javascript code and run in a sandbox. Your code will not have access to some of the globals object (e.g. window) and api reference is bound to the ViewerApi object https://github.com/ai4m-p11/data-sharing-portal/pull/166. In additional API object reference, your code also has access to a viewer object reference, but we currently have no planned usage --- it might be useful to achieve viewer functionality customisation in future.

#### Mermaid Diagram chart

You can include Mermaid Diagram Syntax in code block "```mermaid".
Details of Mermaid Diagram Syntax can be found from: https://mermaid.js.org/intro/syntax-reference.html

````
```mermaid
flowchart TD
    A[Christmas] -->|Get money| B(Go shopping)
    B --> C{Let me think}
    C -->|One| D[Laptop]
    C -->|Two| E[iPhone]
    C -->|Three| F[fa:fa-car Car]
```
````

![CleanShot 2024-12-20 at 11 50 11@2x](https://github.com/user-attachments/assets/1d82d3f4-1cdd-4559-a3ed-c83963ef02b0)

Pie chart:

````
```mermaid
pie title Pets adopted by volunteers
    "Dogs" : 386
    "Cats" : 85
    "Rats" : 15
```
````

![CleanShot 2024-12-23 at 12 01 59@2x](https://github.com/user-attachments/assets/2ef64589-2e14-4ce6-8871-115e42c833a3)

#### [Apache ECharts](https://echarts.apache.org/)

You can include Echart config options json in code block "```echarts" to render visualisation as part of your message.

> You can find echarts config examples here: https://echarts.apache.org/examples/en/index.html

e.g.:
````
```echarts
{"legend":{},"tooltip":{"trigger":"axis","showContent":false},"dataset":{"source":[["product","2012","2013","2014","2015","2016","2017"],["Milk Tea",56.5,82.1,88.7,70.1,53.4,85.1],["Matcha Latte",51.1,51.4,55.1,53.3,73.8,68.7],["Cheese Cocoa",40.1,62.2,69.5,36.4,45.2,32.5],["Walnut Brownie",25.2,37.1,41.2,18,33.9,49.1]]},"xAxis":{"type":"category"},"yAxis":{"gridIndex":0},"grid":{"top":"55%"},"series":[{"type":"line","smooth":true,"seriesLayoutBy":"row","emphasis":{"focus":"series"}},{"type":"line","smooth":true,"seriesLayoutBy":"row","emphasis":{"focus":"series"}},{"type":"line","smooth":true,"seriesLayoutBy":"row","emphasis":{"focus":"series"}},{"type":"line","smooth":true,"seriesLayoutBy":"row","emphasis":{"focus":"series"}},{"type":"pie","id":"pie","radius":"30%","center":["50%","25%"],"emphasis":{"focus":"self"},"label":{"formatter":"{b}: {@2012} ({d}%)"},"encode":{"itemName":"product","value":"2012","tooltip":"2012"}}]}
```
````

will be rendered as:

![CleanShot 2025-04-04 at 16 11 31@2x](https://github.com/user-attachments/assets/b34322c0-9767-4c7e-a5ae-7bb9bd84e533)

> please note: the content in the code block must be valid JSON.

#### SQL Statement / SQLConsole integration

You can include SQL statetment in code block "```sql" to render SQL statement with "Open in SQL Console button".

e.g.:

````
```sql
select * from source(0)
```
````
will be rendered as:

![CleanShot 2025-04-04 at 16 14 11@2x](https://github.com/user-attachments/assets/388ad52d-d244-4dea-bcc0-203156880b97)

Re: SQLConsole, please refer to this quick guide: https://github.com/magda-io/magda/blob/main/docs/docs/sql-console-quick-guide.md

