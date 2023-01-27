CSV on the Web (CoW) was developed for researchers, and in particular for historians. The goal of the tool is to encourage researchers to change their working practices. Instead of compiling only tabular data, CoW now allows anyone to transition to Linked Data.

The [introduction](https://github.com/CLARIAH/COW/wiki/introduction) defines Linked Data, explains the concept of FAIR data, and the process of creating Linked Data. Adapting the Metadata explains how to change the result of CoWs conversion. This section breaks down the components of the JSON schema file. Enriching the Data discusses virtual columns and how to add provenance to your data. The Tutorial on Death Duty Data from 1921 that can be linked to Civil Registry Data provides an in-depth practical example of the entire proces. The Additional Features are for advanced uses of CoW. Finally, the FAQ section includes how to deal with common error messages.  A complete overview of the [contents](#contents) can be found below.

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
   - [What is Linked Data](https://github.com/CLARIAH/COW/wiki/Introduction#what-is-linked-data)
   - [FAIR Data](https://github.com/CLARIAH/COW/wiki/Introduction#how-can-linked-data-also-be-fair-data)
   - [Creating Linked Data](https://github.com/CLARIAH/COW/wiki/Introduction#creating-linked-data)
        - [CoW](https://github.com/CLARIAH/COW/wiki/Introduction#cow)
        - [Docker](https://github.com/CLARIAH/COW/wiki/Introduction#docker)
1. [Adapting the Metadata](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata)
   - [Base URI](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#base-uri)
   - [Prefixes](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#prefixes)
   - [Datatypes](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#data-types)
   - [Column Titles and Descriptions](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#column-titles-and-descriptions)
   - [Triples](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#triples)
        - [Subject (aboutURL)](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#subject-abouturl)
        - [Predicate (propertyURL)](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#predicate-propertyurl)
        - [Object (valueURL/CSVW: value)](https://github.com/CLARIAH/COW/wiki/1.-Adapting-the-Metadata#object-valueurl--csvwvalue)
2. [Enriching the Data](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data)
    - [Virtual Columns](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#virtual-columns)
    - [Adding Provenance](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#adding-provenance)
        - [Publisher](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#publisher)
        - [Creator](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#creator)
        - [References](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#references)
    - [Dates](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#dates)
    - [Geographical Information](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#geographical-information)
    - [If Statement](https://github.com/CLARIAH/COW/wiki/2.-Enriching-the-Data#if-statement) 
3. [Additional Features](https://github.com/CLARIAH/COW/wiki/3.-Additional-Features)
    - [Converting CSVs containing URIs](https://github.com/CLARIAH/COW/wiki/3.-Additional-Features#converting-csvs-containing-uris)
    - [Choosing other RDF types](https://github.com/CLARIAH/COW/wiki/3.-Additional-Features#choosing-other-rdf-types)
        - [Triple notations](https://github.com/CLARIAH/COW/wiki/3.-Additional-Features#triple-notations)
4. Tutorial 
    - Linking 1921 Death Duty Data to Civil Registry Data
5. [FAQ](https://github.com/CLARIAH/COW/wiki/FAQ)
    - [Filling with Leading Zeros](#filling-with-leading-zeros)
    - [Skipping NULL Values](#skipping-null-values)
        - [NULL in Rows](#null-in-rows)
        - [NULL in Multiple Columns](#null-in-multiple-columns)
        - [NULL in Virtual Column](#null-in-virtual-column)

**Next**: [Introduction](https://github.com/CLARIAH/COW/wiki/Introduction)

### Notice 

Anyone who works with data can run CoW and create Linked Data. This wiki is a [good place](https://github.com/CLARIAH/COW/wiki/introduction) to start, but we also recommend some training. Aside from the step-by-step tutorial you can study at your own pace, we offer workshops from time to time.

The wiki is still being expanded on, so please leave your thoughts and comments as [issues](https://github.com/CLARIAH/COW/issues/new).