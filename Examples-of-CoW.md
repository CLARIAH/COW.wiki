Interpreting and editing the CoW JSON file.

The **start** of the JSON file contains the base uri, that determines where your uri's will start with. E.g. in the example below, all uri's will start with "https://iisg.amsterdam/".
```
{
  "@context": [
    "http://csvw.clariah-sdh.eculture.labs.vu.nl/csvw.json", 
    {
      "@base": "https://iisg.amsterdam/", 
      "@language": "en"
    }, 
```


The url at the **end** of the JSON file determines how are uri's for the columns are defined:
```
}, 
  "url": "buurt6.csv"
}
```
results in
```
<https://iisg.amsterdam/buurt6.csv/column/Grond> <http://purl.org/dc/terms/description> "Grond"@en <https://iisg.amsterdambuurt6/provenance/1319c6ae/2018-04-13T15:57> .
```

The more interesting part is in describing the data itself. Suppose we would CoW the following table:
```
properties_name_in_uri	Dienstboden
buurt-a	1.5
buurt-b	2.32
buurt-c	1.96
buurt-d	1.37
```

It would result in a JSON file containing the following table schema:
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
So, as we humans would say: the relationship between the first row (row 0) and a piece of text called "buurt-a" is something referred to as `<https://iisg.amsterdam/vocab/properties_name_in_uri>`. None of this is really helpful at this point. Let's look at the data again:

```
properties_name_in_uri	Dienstboden
buurt-a	1.5
buurt-b	2.32
buurt-c	1.96
buurt-d	1.37
```
So we have a two columns by four rows table. The name of the first column is "properties_name_in_uri" and the name of the second columns is "Dienstboden". Now the Dutchies may have figured this out, but apparently these data are about neighbourhoods (="buurt") and the amount of maids (="Dienstboden") living there (hopefully per 100 inhabitants or so, otherwhise the 1.5 is pretty messy). Anyway: none of this would be obvious to you without some provenance. So let's fix that first by looking more specifically at a column:
```
   {
        "@id": "https://iisg.amsterdam/buurt6.csv/column/properties_name_in_uri", 
        "datatype": "string", 
        "dc:description": "properties_name_in_uri", 
        "name": "properties_name_in_uri", 
        "titles": [
          "properties_name_in_uri"
        ]
      },
```
So our column `properties_name_in_uri` is referred to by a URI: `https://iisg.amsterdam/buurt6.csv/column/properties_name_in_uri`, is of datatype `string` (i.e. the values in our column are pieces of texts), is described as `"properties_name_in_uri"` and its `name` as referred to in the .csv file is `"properties_name_in_uri"`.

Let's make that a bit more sensible, by changing the description and title:
```
   {
        "@id": "https://iisg.amsterdam/buurt6.csv/column/properties_name_in_uri", 
        "datatype": "string", 
        "dc:description": "Name of neighbourhood as described in the dataset", 
        "name": "properties_name_in_uri", 
        "titles": [
          "Property name of neighbourhood in the URI"
        ]
      },
```
which would result in 'triples' such as:
```
<https://iisg.amsterdam/buurt6.csv/column/properties_name_in_uri> <http://purl.org/dc/terms/description> "Name of neighbourhood as described in the dataset"@en <https://iisg.amsterdambuurt6/provenance/1319c6ae/2018-04-13T18:17> .

<https://iisg.amsterdam/0> <https://iisg.amsterdam/vocab/properties_name_in_uri> "buurt-a"^^<http://www.w3.org/2001/XMLSchema#string> <https://iisg.amsterdambuurt6/assertion/1319c6ae/2018-04-13T18:17> .
```

NOTE: These are actually not triples! These are called 'nquads' as their are 4 statements. The first three are your regular `?s ?p ?o` and the third lists the graph in which these triples reside. A graph is a collection of triples. So some of our triples are stored in a graph referred to as 'provenance' and others are stored in a graph called 'assertion'.



 ), specifically to take the xxx continue here why _row could be nice to start out with, what the danger is and how to improve on it xxx