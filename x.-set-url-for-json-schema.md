The url at the **end** of the JSON file is used to set the url for the json-schema
```
}, 
  "url": "buurt.csv-schema"
}
```
results in
```
<https://iisg.amsterdam/buurt.csv> <http://www.w3.org/ns/csvw#url> "buurt.csv-schema"^^<http://www.w3.org/2001/XMLSchema#anyURI> <https://iisg.amsterdambuurt/provenance/1319c6ae/2018-04-15T21:15> .
```

Please consider making these changes yourself in your JSON-schema file. In sum: upload the example [csv file](https://github.com/CLARIAH/COW/blob/master/buurt.csv) in [cattle](http://cattle.datalegend.net) (step 1), edit the meta-data json file according to the instructions above (step 2), and upload the edited JSON-schema file and example .csv file (step 3). Consult [section 0](https://github.com/CLARIAH/COW/wiki/0.-from-plain-to-Linked-Data:-CoW-and-cattle) for more rigorous instructions.