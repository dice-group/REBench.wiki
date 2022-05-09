### Querying RELD
To query **RELD-RDF** datasets, we can set a local instance using these [settings](https://github.com/dice-group/RELD#sparql-endpoint) or
use the live endpoint [here](http://reld.cs.upb.de:8890/sparql)

Some useful queries are available on the ****RELD**** site [here](https://manzoorali29.github.io/#query)

For example, we can run a sample query as:
```
Select all relations that have sentences which have number of token > 150

PREFIX reldv: <https://reld.dice-research.org/schema/>
SELECT DISTINCT ?r
WHERE {
?r reldv:hasSentence ?o.
?o reldv:numOfTokens ?t.
Filter(?t > 150)
}
``` 

[<-Prev](https://github.com/dice-group/REBench/wiki/RELD) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[Next ->](https://github.com/dice-group/REBench/wiki/RELD-Query) 