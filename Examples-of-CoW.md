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
buurt-a	82.17	1.5
buurt-b	83.55	2.32
buurt-c	77.54	1.96
buurt-d	68.32	1.37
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
xxx continue here why _row could be nice to start out with, what the danger is and how to improve on it xxx