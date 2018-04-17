The default json-schema from our [example table](https://github.com/CLARIAH/COW/wiki) would describe the variable "Dienstboden" (= "maids") as:
```
   {
        "@id": "https://iisg.amsterdam/buurt6.csv/column/Dienstboden", 
        "datatype": "string", 
        "dc:description": "Dienstboden", 
        "name": "Dienstboden", 
        "titles": [
          "Dienstboden"
        ]
      }, 
```


And result in triples such as this one:
```
<https://iisg.amsterdam/26> <https://iisg.amsterdam/vocab/Dienstboden> "1,31"^^<http://www.w3.org/2001/XMLSchema#string> 
?s                          ?p                                         ?o
```

The `?s` consists of the base uri (here: `https://iisg.amsterdam`) and the row number of the file (the first row, is `0`). Why the row-number? Well, that's defined by default in this part of the table schema:
```
"tableSchema": {
    "aboutUrl": "{_row}", 
    "columns": [
```
The `{_row}` part needs some explaining. The `{}` indicate that CoW needs to do something special, some `Jinja`. Here the `Jinja` is to add to the aboutUrl a `_row`, are a row number as we humans would call it. So the `aboutUrl` is constructed from:
* the base URI: defined with `"@base": "https://iisg.amsterdam/", `
* the `"aboutUrl"` under `"tableSchema"`: `{_row}`
resulting for row 0 in
```
<https://iisg.amsterdam/0> <https://iisg.amsterdam/vocab/properties_name_in_uri> "buurt-a"^^<http://www.w3.org/2001/XMLSchema#string>
?s                         ?p                                                    ?o
```
## IMPORTANT NOTE
It's imperative to change the overall aboutUrl in the tableSchema. The reason is that the subject URI's are not unique and as a result you'll get `<https://iisg.amsterdam/0>` as URI referring to 'things' from various files. So the least one can do is extent the aboutUrl:

```
"tableSchema": {
    "aboutUrl": "myProject.csv/{_row}", 
    "columns": [
```
resulting in triples such as:
```
<https://iisg.amsterdam/myProject.csv/0> <https://iisg.amsterdam/vocab/properties_name_in_uri> "buurt-a"^^<http://www.w3.org/2001/XMLSchema#string>
?s                         ?p                                                    ?o
```
It doesn't really matter what you add to the aboutUrl, as long as it is highly likely to be unique. In that sense, the example above is a poor choice, because the extended aboutUrl could relate to any file from anyone.

Another way to make the aboutUrl unique is to actually capture values from the .csv files itself. E.g. you could use an id if present in the file. In the example there are no id's, but the names of neighbourhoods (unique in our example) could be used instead:
```
"tableSchema": {
    "aboutUrl": "myProject.csv/{properties_name_in_uri}", 
    "columns": [
```
generating triples such as:
```
<https://iisg.amsterdam/myProject.csv/buurt-a> <https://iisg.amsterdam/vocab/properties_name_in_uri> "buurt-a"^^<http://www.w3.org/2001/XMLSchema#string>
?s                         ?p                                                    ?o
```
This also has another advantage: we now added some meaning to the URI, as we know what neighbourhood the URI is referring to. It also has a disadvantage: we loose the information on the row from which the information was taken. So it is important to think about how you would like to represent your triples: is a more substantive URI more important than a provenance related URI?

While it doesn't make too much sense, we could of course have both the row and neighbourhood as an id variable:
```
"tableSchema": {
    "aboutUrl": "myProject.csv/id-{_row}-{properties_name_in_uri}", 
    "columns": [
```
generating triples such as:
```
<https://iisg.amsterdam/myProject.csv/id-0-buurt-a> <https://iisg.amsterdam/vocab/properties_name_in_uri> "buurt-a"^^<http://www.w3.org/2001/XMLSchema#string>
?s                         ?p                                                    ?o
```
