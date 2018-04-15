When transforming data into Linked Data, it is important to define the datatype of each column. Proper datatype definitions leave you more flexible when querying your data later on. Datatypes are described using the `xsd:` prefix. Common datatypes are:
* xsd:string for text
* xsd:int for whole numbers below 64k
* xsd:integer for any whole number
* xsd:float for numbers with decimals
* xsd:gYear to describe years

By default CoW reports the datatype for all variables as a string. Below we change the datatype for the number of maids by neighbourhood ('Dienstboden') into `xsd:float`.
```
      {
        "@id": "https://iisg.amsterdam/buurt6.csv/column/Dienstboden", 
        "datatype": "xsd:float", 
        "dc:description": "Dienstboden", 
        "name": "Dienstboden", 
        "titles": [
          "Dienstboden"
        ]
      }, 
```