Wikidata can be described as the database for Wikimedia projects, including Wikipedia. It has more than 50 million data items and can be edited and used for free by everyone similar to Wikipedia. Various kinds of data reside in Wikidata. Wikidata is free and the data inside can be read and edited by both humans and the machines. 

Wikidata uses SPARQL as a query language. Unlike relational tables in SQL, there is no link between items and tables. Instead, the items are linked to each other similar to a graph or a network. The relation can be described using three main elements: subject, predicate and object. An example is as following:

France(Subject) has the capital(predicate) Paris(object).
The European Union(Subject) has the member(predicate) France(object).

To construct a query, we need the identifiers of the subject and the predicate

An example query is like below:

SELECT ?country
WHERE 
{
  ?country   wdt:P463     wd:Q458.  #country   #member of   #European Union
}

