CSV on the Web (CoW) was developed for researchers, and in particular for historians. The goal of the tool is to encourage researchers to change their working practices. Instead of compiling only tabular data, CoW now allows anyone to transition to Linked Data.

The [introduction](https://github.com/CLARIAH/COW/wiki/introduction) defines Linked Data, explains the concept of FAIR data, and the process of creating Linked Data. Adapting the Metadata explains how to change the result of CoWs conversion. This section breaks down the components of the JSON schema file. Enriching the Data discusses virtual columns and how to add provenance to your data. The Tutorial on Death Duty Data from 1921 that can be linked to Civil Registry Data provides an in-depth practical example of the entire proces. The Additional Features are for advanced uses of CoW. Finally, the FAQ section includes how to deal with common error messages. A complete overview of the [contents](#contents) can be found below.

## Examples
The examples in Adapting the Metadata and Enriching the Data are based on the following two columns by four rows dataset [buurt.csv](https://github.com/CLARIAH/COW/blob/base/examples/buurt.csv):

```
properties_name_in_uri |  Dienstboden
---------------------------------------
buurt-a                |  1,5
buurt-b                |  2,32
buurt-c                |  1,96
buurt-d                |  1,37
```
Where 'properties_name_in_uri' contains names of neighbourhoods in Amsterdam in the 19th century and 'Dienstboden' refers to the number of maids within a neighbourhood.

Occasionally, we use another [example file](https://github.com/CLARIAH/COW/blob/base/examples/cow_person_example.csv):
```
personID | surname | male | occupation
------------------------------------------
012      | Fumes   | 0    | chimney sweep
013      | Careful | 1    | nurse
017      | Bushman | 1    | shrubber
019      | Oak     | 0    | woodturner
```

## Contents
[Introduction](https://github.com/CLARIAH/COW/wiki/Introduction)
   - What is Linked Data
   - FAIR Data
   - Creating Linked Data
        - CoW
        - Docker
1. Adapting the Metadata
   - Base URI
   - Prefixes
   - Datatypes
   - Column Titles and Descriptions
   - Triples
        - Subject (aboutURL)
        - Predicate (propertyURL)
        - Object (valueURL/CSVW: value)
2. Enriching the Data
    - Adding Data using Virtual Columns
    - Adding Provenance
3. Tutorial 
    -  Linking 1921 Death Duty Data to Civil Registry Data
4. Additional Features
    - Converting CSVs containing URIs
    - Choosing other RDF types
5. FAQ

### Notice 

CoW doesn't moo for anyone. If you have never heard of Linked Data AND are easily put off by computer code, we believe it will be hard to work with CoW. This is a [good place](https://github.com/CLARIAH/COW/wiki/0.-from-plain-to-Linked-Data:-CoW-and-cattle) to start, but we recommend some training first (basically anywhere, but you could follow one of our 1-day workshops). That said, with some introduction, anyone with a BA in history should be able to run CoW and create Linked Data.

The wiki is still being expanded on, so please leave your thoughts and comments as [issues](https://github.com/CLARIAH/COW/issues/new).